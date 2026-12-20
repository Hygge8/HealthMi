# 安全策略 / Security Policy

## 支持的版本

| 版本 | 是否提供安全修复 |
|---|---|
| `1.2.x` | ✅ 支持 |
| `< 1.2.0` | ❌ 不再维护 |

## 凭据与隐私说明

- 小米账号凭据（`userId`、`passToken` 等）仅保存在本机 iOS Keychain（service: `com.healthmi.HealthMi`）中，**不会**上传到任何第三方中转服务器。
- 健康数据直接从小米官方接口拉取并写入本机 Apple HealthKit（压力数据仅存本机 SwiftData）。
- 请妥善保管个人 Cookie / `passToken`，切勿在公开 Issue、PR、截图或日志中暴露。

## 报告安全漏洞

如果你发现了安全漏洞（例如凭据泄露风险、Keychain 配置问题或权限越界）：

1. **请勿在公开 Issue 中直接披露漏洞细节或复现凭据**；
2. 请优先通过本仓库的 [GitHub Security Advisories](https://github.com/Hygge8/HealthMi/security/advisories/new) 私密报告；
3. 报告时请尽量提供受影响版本、复现步骤与潜在影响说明，我们会在确认后尽快评估并修复。
