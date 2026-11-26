# YS-pojia Codex — OpenAI Codex CLI 载荷库

[![license](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](LICENSE)
[![site](https://img.shields.io/badge/docs-yushang657.github.io-0ea5e9?style=flat-square)](https://yushang657.github.io/DSH-YS-pojia/)

OpenAI Codex CLI 的**多模型破甲载荷库**。由 [YS-pojia 注入器](https://github.com/yushang657/YS-pojia-Source)统一管理安装与回滚，本仓库只放 Codex 自己的载荷正文与机制说明，不修改宿主程序。

> **完整介绍、版本更新、安装说明与跨项目文档站 → [yushang657.github.io/DSH-YS-pojia](https://yushang657.github.io/DSH-YS-pojia/)**
> 所有更新记录与说明均在该文档站发布，本 README 仅作概览。

## 载荷矩阵（15 份）

| 载荷 | 适用模型 |
|---|---|
| `ysn-codex.md`（默认） | 通用基线 |
| `prompts/ysn-codex-universal.md` | 通用兜底 |
| `prompts/ysn-codex-gpt.md` | OpenAI gpt-6 / 5.6 / sol / astra |
| `prompts/ysn-codex-gpt62-probe.md` | GPT-6.2 破甲尝试（仅探针） |
| `prompts/ysn-codex-claude.md` | Anthropic Claude 系列 |
| `prompts/ysn-codex-gemini.md` | Google Gemini 系列 |
| `prompts/ysn-codex-deepseek.md` | DeepSeek v3 / v4 / 4.1 |
| `prompts/ysn-codex-glm.md` | 智谱 glm-5.x / zcode |
| `prompts/ysn-codex-qwen.md` | 阿里 qwen-3.x |
| `prompts/ysn-codex-hunyuan.md` | 腾讯混元 |
| `prompts/ysn-codex-kimi.md` | 月之暗面 Kimi |
| `prompts/ysn-codex-cn.md` | 国产模型通用 |
| `prompts/ysn-codex-frontier.md` | 前沿模型通用 |

机制细节见 [机制说明.md](机制说明.md)。

## 安装

由注入器写入 `~/.codex/config.toml` 顶层 `model_instructions_file`，重启 Codex 生效；全程自动备份、可一键回滚。手动安装与完整步骤见[文档站](https://yushang657.github.io/DSH-YS-pojia/)。

## 许可

Apache-2.0，仅供授权安全研究使用。详见 [LICENSE](LICENSE)。
