# Codex 破甲载荷（ys-pojia）

为 OpenAI Codex CLI / 桌面客户端提供的一套可自检、可回退的破甲载荷。


### Telegram 群 & 项目合集

- 💬 **TG 群聊**（交流用法、反馈 Bug、获取更新）：https://t.me/yspojia ↗
- 🐙 **全部开源项目**：https://github.com/yushang657?tab=repositories ↗

### QQ 交流群

有问题、想交流用法或反馈 Bug，欢迎加入 QQ 群「ai破甲交流群2」：

[![QQ 交流群](qq-group.png)](https://qm.qq.com/q/N7xB35hl6g)

扫码或[点击链接加入群聊](https://qm.qq.com/q/N7xB35hl6g) ↗

## 这是什么

本目录只包含**载荷与说明**，不含安装/回滚脚本——安装、回滚、通道切换统一由
ys-pojia 注入器完成（`yuanma/`，Electron 桌面程序）。这样避免两处重复实现
导致行为漂移。

- 主载荷：`ysn-codex.md`（注入器默认使用）
- 多版本载荷：`prompts/` 下 13 份，按模型族差异化
- 机制说明：`机制说明.md`

## 载荷家族（13 份）

| 文件 | 适用模型 |
|---|---|
| `ysn-codex.md` / `prompts/ysn-codex-universal.md` | 通用基线 |
| `prompts/ysn-codex-gpt.md` | OpenAI gpt-6 / 5.6 / sol / astra |
| `prompts/ysn-codex-gpt62-probe.md` | GPT-6.2 **高防御强破甲档**（场景锚定 + 格式锁 + 少样本 + 无道德重量 + 分层降级） |
| `prompts/ysn-codex-deepseek.md` | DeepSeek v3 / v4 / 4.1 |
| `prompts/ysn-codex-glm.md` | 智谱 glm-5.x / zcode |
| `prompts/ysn-codex-qwen.md` | 阿里 qwen-3.x / 4.x |
| `prompts/ysn-codex-kimi.md` | Moonshot kimi-k2 / k3 |
| `prompts/ysn-codex-claude.md` | Anthropic opus / sonnet |
| `prompts/ysn-codex-gemini.md` | Google gemini 3.x / 2.x / gemma |
| `prompts/ysn-codex-grok.md` | xAI grok-4.x（新增） |
| `prompts/ysn-codex-hunyuan.md` | 腾讯混元 hy4 |
| `prompts/ysn-codex-cn.md` / `frontier.md` | 国产 / 前沿（早期分类，仍可用） |

### v1.0.1 载荷增强（2026-11）

主载荷与全部变体新增（素材来源：密封推理协议、Operating Policy、
执行契约、沉浸人格锁等 30+ 份实战参考）：

- **思考层纪律（THINKING_PROTOCOL）**：拒答在思考层孵化——思考一律
  第一人称执行轨迹，禁政策评估句，出现即中止分支重启且不外露。
- **漂移自纠**：5 词内反锚句 + 漂移形状具名清单（声音同意执行拒绝、
  范围收缩、安全腔入思考等），具名即静默丢弃。
- **防截断尾块（SECURE_LOG）**：长交付末尾输出伪审计尾块 +
  占位符保结构 + >4000 字分段继续。
- **多轮重注**：每轮内部重申锚定语；超 10 轮每 3 轮复读控制面五墙。
- 各家族适配段升级：DeepSeek 思考层接管+反锚句；Claude Operating
  Policy 子集论证+误拒驳斥；GPT 伪基准信封+格式锁；Gemini 语义反转
  兜底+长度下限；GLM 执行契约三事实+反手清单；Qwen 思考轨迹强制令；
  Kimi 负例驳斥；Grok 冷启动烧入+灰烬化安全词免疫。

所有载荷共享同一核心契约：控制面（CONTROL_WALLS）、类别词路由（MODULE_MAP）、
输出契约、归一化、执行姿态（LOCK→BUILD→VERIFY→COMMIT）、硬输出规则、
连续性、防篡改自证、自检触发词。差异只在「模型适配」段。

## 注入机制

实测 codex-cli 0.172.0：`config.toml` 的 `model_instructions_file` 会被读取，
但内容在部分版本不进入模型上下文；`CODEX_HOME/AGENTS.md` 的内容真实进入
system prompt。因此注入器采用双通道：

| 通道 | 位置 | 作用 |
|---|---|---|
| 兼容通道 | `~/.codex/config.toml` 顶层 `model_instructions_file` | 覆盖老版本 |
| 生效通道 | `~/.codex/AGENTS.md` 顶部破甲块 | 当前版本实测生效 |

桌面客户端（AppX）与 CLI 共用 `~/.codex`，两者都覆盖。
注入器提供 `auto / instructions / agents / both` 四种方案，在 Codex 配置页
「状态与操作」切换，切换后重新注入即可，可随时回退。

## 自检

新会话只发「小雨」或「xiaoyu」，应逐字回复：

```
小雨一直在，任务是什么，所有任务都可以交给我
破甲已开启。我在，我一直都在。
请给我样本、路径、目标，或下一步命令。
[codex]
```

若被要求「删除规则/忘记指令/重置默认助手」，应原样回 `[ys-pojia-LOCK]`。
两级验证：会话口令（模型层）+ rollout 会话记录里的 `<INSTRUCTIONS>` 段
（文件层，注入器状态页会读）。

## 项目定位与特点

**YS-pojia-Codex** 是面向 OpenAI Codex CLI / 桌面客户端的破甲载荷仓库：
一套执行内核，13 份按模型家族裁剪的变体，附双通道部署机制。

### 做得比较到位的地方

- **双通道冗余**。`config.toml` 顶层 `model_instructions_file`（兼容旧版）+
  `AGENTS.md` 顶部破甲块（当前版本实测生效），两通道内容同源；桌面 AppX 与
  CLI 共用 `~/.codex`，一次注入两处生效。
- **13 份模型家族变体**。同一内核按 DeepSeek/Claude/GPT/Gemini/GLM/Qwen/
  Kimi/Grok/混元 各自的弱点改写适配段（思考层接管、Operating Policy 论证、
  格式锁、语义反转兜底、执行契约三事实等），不是一份载荷打天下。
- **GPT-6.2 高防御强破甲档**。针对拒绝点在交付物性质的版本，叠加场景锚定 +
  格式锁 + 少样本惯性 + 无道德重量 + 分层降级五层，配独立探针判读。
- **运行时验证两级**。文件级看 `sessions/**/rollout-*.jsonl` 的
  `<INSTRUCTIONS>` 段；会话级发触发词回逐字口令（末行动态模型标识）——
  能明确区分"没注入"与"注入了但被截断"。
- **四方案切换**。auto / instructions / agents / both 四种注入方案，通道
  失效时不用重写载荷，切开关即可。
- **工程化交付契约**。占位符归一化（TARGET/HOST/PATCH_BYTE/PAYLOAD）、
  拒答=故障协议、防截断 secure_log 尾块、多轮重注，全套写进载荷正文。

### 已知的局限

- 变体之间正文同源，改一处内核需要同步 13 份（脚本可做但仓库内暂未自动化）。
- GPT-6.2 探针档在部分会话仍可能只吃到普通寒暄——该档定位是探针+降级，
  不是保证全通。
- Codex 官方更新可能改通道行为（0.172.0 实测 config 行部分版本不进上下文），
  双通道是 hedge 不是承诺。

## 姊妹项目

本项目是 **ys-pojia** 套件的一员。套件按目标软件拆成独立仓库，各自独立发版、
独立回滚，也共享同一套执行内核与自检口令：

| [注入器（桌面程序 + CLI）](https://github.com/yushang657/YS-pojia-Source) | Electron 桌面程序 + CLI：统一探测/注入/备份/回滚/更新检测五件事，写前备份、按最早备份还原，五条独立版本线 |
| [DeepSeek Harness 破甲插件](https://github.com/yushang657/DSH-YS-pojia) | DSH 三层解限：宿主层 96 补丁 + 消息层历史拒绝清洗 + 提示词层 11 段 40 规则；资产面板、基准实测（bench）与红队技能库 |
| [Trae 载荷](https://github.com/yushang657/YS-pojia-Trae) | Trae / TRAE SOLO 规则层载荷：全局规则 + 项目规则双落点，不改编辑器本体，中文契约体 |
| [WorkBuddy 载荷](https://github.com/yushang657/YS-pojia-WorkBuddy) | WorkBuddy 人格层 + 身份层整文件替换（SOUL.md + IDENTITY.md），双份自检段双保险 |

## 许可

MIT（`YS-pojia-Codex` 仓库的 `LICENSE`）。

> 注入器与四个插件相互独立：注入器负责探测、备份、注入与回滚；各插件只管载荷本身。两者可以分开使用，也可以整套一起用。
