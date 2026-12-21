# 项目文档

- [产品设计](../DESIGN.md)：主题定位、成员范围与成功标准。
- [中文使用说明](../README.zh.md) · [English README](../README.md)
- [版本日志](../CHANGELOG.md)

## 使用

先按[使用说明](../README.zh.md)选择所需成员。
启用口述润色后，可在其设置中选择 Apple 端侧模型或 DSH 模型。
换用其他识别引擎不影响润色。开启草稿术语校对后，即使不使用听写也能查看、采用或忽略建议。
是否允许润色模型参考自定义术语，在口述润色中单独决定。

## 兼容条件

需要 DeepSeek Harness `0.3.0-rc.4` 或更新版本（同一 `0.3.0` 版本线）。
千问在 Windows、Linux 和 Intel Mac 上使用 CPU，在 Apple 芯片 Mac 上默认使用 MLX。
支持的架构与系统依赖见[千问平台说明](https://github.com/miorin-chan/dsh-qwen3-asr/blob/main/README.zh.md)。

## 安装

1. 开发版使用相邻的 `dsh-qwen3-asr`、`dsh-dictation-refine` 和 `dsh-draft-glossary` 仓库。
   先分别完成各自构建。
2. 在聚合包目录运行 `pnpm install --frozen-lockfile`，再执行 `npm run build`。
3. 在未安装独立成员的一次性配置档中，打开 **插件 → 添加插件** 并选择聚合包目录。
4. 按需开启千问或术语校对。已经通过总管理卡或场景设置管理独立成员的配置档，应继续沿用独立成员。

[聚合清单](../aggregate.yml)声明成员的顺序与来源。
生成器会复制源插件的行 ID 与初始配置。
卡片的启停由配置档的 bundle 选择管理，卡内开关按行 ID 管理。

## 维护

使用 Node.js 22.18 或更新版本。
更新成员时先改 [aggregate.yml](../aggregate.yml)，运行 `pnpm exec dsh-aggregate generate .`，
再执行 `pnpm install`、`npm run build` 与 `npm run check`，并同步提交依赖清单、锁文件与生成产物。
`npm test` 重新生成并检查，`npm run check` 做只读漂移校验。
三个成员发布后，按 `dsh-release pin-aggregates` 的流程将本地链接替换为精确版本，重新安装、构建和检查，
然后执行 `pnpm exec dsh-aggregate verify-release .` 与 `npm pack --dry-run --json`。

在一次性 Web 配置档中核对整卡、逐行启停、切换识别引擎后的润色以及关闭语音输入后的术语建议。

## 验证记录

### 0.1.1

2026-12-18 在 DSH `0.3.0-rc.4` 的一次性 Web 环境中确认了默认开关。
启用内置「语音输入」后，千问和口述整理均可单独启停。
停用整卡会卸载两个成员，重新启用后恢复原有开关。
在桌面运行时另用固定转写文本验证了自动精简、偏好恢复和词表隔离。

### 0.1.0

2026-12-18 在 DSH `0.3.0-rc.4` 中完成两个成员的构建与测试，
并通过 `node tools/dsh-plugin-canary/cli.mts dsh-atlas-voice --prebuilt --plugins-page` 的一次性 Web profile 检查：
hero、session、plugins 三个阶段均为 338 active，零退槽、零插槽崩溃、零模块错误、零选择器漂移。
本机 desktop profile 迁移后只保留 `@miorin/dsh-atlas-voice` 聚合包，两个独立成员包已移除，
成员行沿用 `qwen3-asr-1.7b` 与 `dsh-dictation-refine`。
