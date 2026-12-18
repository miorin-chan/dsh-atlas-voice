# 项目文档

- [产品设计](../DESIGN.md)：主题定位、成员范围与成功标准。
- [中文使用说明](../README.zh.md) · [English README](../README.md)
- [版本日志](../CHANGELOG.md)

## 使用

- [语音输入（Qwen3-ASR）](https://github.com/miorin-chan/dsh-qwen3-asr/blob/v0.1.1/README.zh.md)。
  在「插件」中先开启内置「语音输入」，再开启千问行。
  在千问详情页选择并准备好模型，再设为当前语音输入引擎。
  千问行默认关闭。
- [口述整理](https://github.com/miorin-chan/dsh-dictation-refine/blob/31999cf5d39802fe50d1a6bfa6737ffd3e7b1a69/README.zh.md)。
  输入框旁可整理与术语相关的草稿写法，并管理全局和工作区术语表。
  自动精简目前只与千问配合可用；其他引擎、键入和粘贴的草稿可以手动整理。

## 兼容条件

需要 DeepSeek Harness `0.3.0-rc.4` 或更新版本（同一 `0.3.0` 版本线）。
聚合包 `0.1.1` 包含千问 `0.1.1` 和口述整理 `0.1.0`。
千问在 Windows、Linux 和 Intel Mac 上使用 CPU，在 Apple 芯片 Mac 上默认使用 MLX。
支持的架构与系统依赖见[千问平台说明](https://github.com/miorin-chan/dsh-qwen3-asr/blob/v0.1.1/README.zh.md)。

## 安装

1. 在聚合包目录运行 `pnpm install`，再执行 `npm run build`。
2. 如果目标 profile 已单独安装任何成员包（含旧包名的口述整理），记下开关状态并移除独立安装，避免行 ID 重复。
3. 在 **插件 → 添加插件** 选择聚合包目录，然后恢复各成员开关状态。
4. 需要语音输入时，在插件页启用内置「语音输入」和千问3-ASR，再选择并准备模型。

[聚合清单](../aggregate.yml)声明成员的顺序与来源。
发布前将其中的本地 `link:` 改为精确版本，安装固定版本并运行 `npm run build` 与 `npm run check`。
生成器会复制源插件的行 ID 与初始配置；卡片的启停由 profile 的 bundle 选择管理，卡内开关按行 ID 管理。

## 维护

在 Node.js 22.18 或更新版本运行 `pnpm install`。更新成员时先改 [aggregate.yml](../aggregate.yml)，安装固定版本，
再执行 `npm run build` 与 `npm run check`，并同步提交依赖清单、锁文件与生成产物。
`npm test` 重新生成并检查，`npm run check` 做只读漂移校验。
发布前删除本地链接，按 `dsh-release pin-aggregates` 的流程固定成员版本，
执行 `pnpm exec dsh-aggregate verify-release .` 与 `npm pack --dry-run --json`。

在一次性 Web profile 中核对整卡、逐行启停和自动精简的当前边界。
迁移已有 profile 时，先记录开关状态，移除独立成员，再安装本聚合包并核对各行。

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
