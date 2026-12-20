# 贡献指南 / Contributing to HealthMi

欢迎为 **HealthMi** 提交 Issue、改进文档或贡献代码！

## 开发环境准备

- macOS + Xcode 16+（Swift 6.0，启用 `SWIFT_STRICT_CONCURRENCY = complete`）
- [XcodeGen](https://github.com/yonaskolb/XcodeGen)：`brew install xcodegen`
- iOS 17.0+ 模拟器或真机

## 开发流程

1. Fork 本仓库并创建你的功能分支：

```bash
git clone https://github.com/Hygge8/HealthMi.git
cd HealthMi
git checkout -b feat/your-feature-name
```

2. 若新增、删除源码文件或修改了 `project.yml`，请重新生成工程文件：

```bash
xcodegen generate
```

3. 运行模拟器编译与单元测试，确保全部通过：

```bash
xcodebuild -project HealthMi.xcodeproj -scheme HealthMi \
  -destination 'generic/platform=iOS Simulator' \
  CODE_SIGNING_ALLOWED=NO build

xcodebuild -project HealthMi.xcodeproj -scheme HealthMi \
  -destination 'platform=iOS Simulator,name=iPhone 16 Pro' \
  CODE_SIGNING_ALLOWED=NO test
```

## 代码与提交规范

- 遵循 Swift 6 严格并发检查（`Sendable`、`@MainActor` 隔离等），避免新增并发警告。
- 修改小米云端加解密或协议解析逻辑时，请同步补充或校验 `HealthMiTests/MiCryptoTests.swift` 与 `MiParserTests.swift` 固定测试向量。
- **切勿提交敏感信息**：请勿在代码、配置、测试或日志截图中包含真实的 `userId`、`passToken`、Cookie 或个人 Apple Developer `DEVELOPMENT_TEAM` ID。
- 提交信息建议使用 Conventional Commits 风格（如 `feat:`、`fix:`、`docs:`、`ci:`、`refactor:`、`test:`）。

## 提交 Pull Request

请在 PR 描述中说明变更动机、影响范围与测试方式，并确认 GitHub Actions `iOS Build and Tests` 全部通过。
