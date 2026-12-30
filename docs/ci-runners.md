# CI macOS Runner 策略（ExarotonAPI）

> **状态**：现行｜**最后更新**：2026-12-30
> 适用范围：`.github/workflows/ci.yml`。

- **日常 PR / push 固定 `macos-15-intel`**（标准 Intel 池，独立于紧缺的 arm64 池，
  避开 `macos-26-intel` 已知偶发挂死 `actions/runner-images#15596`）。
- **主架构 arm64 保留**：每日 `schedule` 在 `macos-26`（arm64）完整重跑；`workflow_dispatch`
  可用 `runner` 输入手动指定 `macos-26`。
- 依据：`actions/runner-images#15291`（macOS arm64 hosted 容量不足，15 分钟未分配自动取消，
  `timeout-minutes` 不延长排队）、`actions/runner#4833`；`macos-15` 系列 2027-08-02 开始弃用、
  2027-11-29 停止支持（`#15456`），届时评估切到 `macos-26-intel`。
- 缓存 key 含 `runner.arch`，避免跨架构恢复失效；job 名与 required check 不变。
- **回退**：手动触发用 `runner: macos-26`；整体回退把 `runs-on` 改回 `macos-26`/`macos-15`
  并移除 `schedule`，提交 revert PR 即可。
