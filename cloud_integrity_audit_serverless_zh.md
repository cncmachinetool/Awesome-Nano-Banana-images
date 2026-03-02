# 云数据完整性审计（PoS/PDP）在对象存储中的 Serverless 部署细节

> 适用对象：基于 S3 兼容对象存储（AWS S3、阿里云 OSS、腾讯云 COS、华为云 OBS、MinIO）部署数据完整性审计系统。

## 1. 目标与边界

- **目标**：在不频繁下载全量对象的前提下，验证云端对象是否仍被完整持有（Proof of Storage / Possession）。
- **边界**：
  - 审计证明“持有性/完整性概率高”，不等于业务语义正确性。
  - 若对象已被合法覆盖（版本升级），审计应以新版本元数据为准。

## 2. 参考架构（Serverless）

核心组件建议：

1. **对象存储 Bucket**：保存原始对象及分片/标签（tag）对象。
2. **上传触发函数（Upload Init Function）**：由对象创建事件触发，负责参数生成、标签写入、元数据登记。
3. **调度器（Scheduler/Cron）**：定时触发审计任务。
4. **审计函数（Audit Function）**：生成 challenge，拉取必要标签，验证 proof。
5. **元数据表（NoSQL）**：保存对象审计参数、版本号、抽样策略、最近审计结果。
6. **队列（可选）**：审计任务削峰，控制并发与重试。
7. **告警（监控）**：审计失败或超时时推送告警。

## 3. 数据模型与用户定义元数据（User-defined Metadata）

对象上传后，建议在对象元数据（`x-amz-meta-*` 或等价字段）写入以下字段：

- `x-meta-audit-scheme`: `pos-v1` / `pdp-v1`
- `x-meta-audit-kid`: 密钥ID（非密钥本体）
- `x-meta-audit-block-size`: 分块大小（如 `4194304`）
- `x-meta-audit-block-count`: 块数量
- `x-meta-audit-tag-root`: 标签集合对象前缀或 Merkle Root
- `x-meta-audit-version`: 审计元数据版本号（与对象版本绑定）
- `x-meta-audit-created-at`: 初始化时间戳

同时在 NoSQL 中保存“强一致审计记录”（避免仅依赖对象元数据）：

- `object_key`, `version_id`, `etag`
- `scheme`, `kid`, `block_size`, `block_count`
- `tag_locator`（标签对象地址）
- `merkle_root`（可选）
- `audit_policy`（频率、抽样块数、失败阈值）
- `last_audit_at`, `last_audit_result`

> 关键建议：**对象元数据用于快速路由，NoSQL 记录用于权威校验与审计追踪**。

## 4. 上传与预处理流程

1. 客户端分片上传对象（支持 multipart）。
2. 上传完成触发 Upload Init Function：
   - 读取对象版本信息（`version_id`）。
   - 流式读取对象，按 `block_size` 计算审计标签（如 BLS/RSA 同态标签或哈希链/Merkle 叶子）。
   - 将标签写入专用前缀（如 `audit-tags/{object_key}/{version_id}/...`）。
   - 回写对象用户元数据字段。
   - 写入 NoSQL 审计记录。
3. 函数返回并记录指标（耗时、失败重试次数）。

### 实践参数建议

- `block_size`: 1–8 MiB（大对象偏大块，小对象偏小块）。
- `challenge_size`: 每次抽样 300–1000 块（视风险与成本）。
- 对超大对象采用“冷热分层频率”：
  - 热数据：每天/每周审计
  - 冷数据：每月审计

## 5. 周期审计（Challenge/Proof/Verify）

1. 调度器按策略扫描 NoSQL 中到期对象。
2. 审计函数生成随机挑战：
   - 随机块索引集合 `I`
   - 系数集合 `v_i`
3. 审计函数请求存储侧返回证明材料（或直接拉取标签并本地计算）。
4. 验证函数执行：
   - `Verify(pk, chal, proof, aux)`
5. 将结果写入 NoSQL：通过/失败、耗时、失败原因。
6. 连续失败超过阈值，触发告警并自动升级（人工复核、对象隔离、跨区恢复）。

## 6. 多租户与权限

- 每租户独立 `kid` 与审计策略。
- 使用最小权限 IAM：
  - Upload Init Function：`GetObject`, `PutObjectTagging/Metadata`, `PutObject`(tag prefix), `UpdateItem`。
  - Audit Function：`GetObject`(tag prefix), `Query/Update NoSQL`, `Publish Alarm`。
- 密钥由 KMS/HSM 托管；函数只拿到短期解密权限。

## 7. 版本化、覆盖与删除

- **必须开启对象版本化**。
- 审计记录以 `(object_key, version_id)` 作为主键。
- 删除场景：
  - 软删除（Delete Marker）出现时，保留历史版本审计记录。
  - 生命周期归档后，仅对活跃版本高频审计，归档版本低频抽检。

## 8. 成本与性能优化

- 标签与对象解耦，减少全量对象读取。
- 将高频审计对象打包 challenge 批处理（减少函数冷启动）。
- 对审计函数启用预置并发（Provisioned Concurrency）或等价能力。
- NoSQL 使用 TTL 清理过旧审计明细，仅保留聚合统计。

## 9. 安全与合规控制点

- challenge 随机源必须使用 CSPRNG。
- proof 请求和结果写入必须带请求签名与审计日志。
- 禁止在用户元数据中放明文密钥，只放 `kid`。
- 审计日志建议落地到不可篡改存储（WORM/对象锁）。

## 10. 可落地最小实现（MVP）

- Day 1：
  - 对象上传触发函数 + NoSQL 元数据表 + 每日定时审计。
- Day 7：
  - 支持对象版本、失败重试、告警通知。
- Day 30：
  - 分租户策略、成本分层、合规留痕看板。

---

## 示例：对象用户元数据（JSON 视图）

```json
{
  "x-meta-audit-scheme": "pos-v1",
  "x-meta-audit-kid": "kms-key-tenant-a-v3",
  "x-meta-audit-block-size": "4194304",
  "x-meta-audit-block-count": "275",
  "x-meta-audit-tag-root": "audit-tags/customer-a/invoice-2026-01.pdf/v123/",
  "x-meta-audit-version": "v123",
  "x-meta-audit-created-at": "2026-03-02T08:00:00Z"
}
```

## 示例：审计任务伪代码

```text
for each object in due_objects:
  meta = load_audit_record(object_key, version_id)
  chal = gen_challenge(meta.block_count, k=500)
  proof = get_proof(meta.tag_locator, chal)
  ok = verify(meta.scheme, meta.kid, chal, proof, meta.merkle_root)
  save_result(object_key, version_id, ok)
  if not ok and consecutive_failures >= threshold:
      alarm(object_key, version_id)
```
