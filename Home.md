本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向科学计算、计算机辅助工程（CAE）、计算流体力学（CFD）、有限元分析（FEA）、偏微分方程（PDE）数值求解器、高性能计算（HPC）及高可靠系统软件研发，统一适配 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude`）、**DeepSeek Harness**（`dsh`）与 **OpenCode**（`opencode`）。

全部运行期脚本基于单一基线 **Python 3.14+ 纯标准库**（直接复用内置 `compression.zstd`、`sqlite3` 与 `tomllib`，零第三方 pip 依赖），支持 Windows、WSL 2 与 Linux；科研域公理核验配套固定版本 **Lean 4.36.0** 内置 `Init` 内核重放。**安装任一客户端即可独立主持日常课题研发**；同时配置多个客户端时，可按需通过零上下文选型卡调用异源模型开展独立审查或协作。

> **维护约定**：本 Wiki 提供五客户端操作速查、单仓双域导览与常见问题索引，细则与动态规模计数统一以 `main` 分支基准文档为准，不硬编码易过期的统计数字。当前角色与模型基线见仓库 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-interop/fleet_profile.json)（本机私有覆盖存放于不进 Git 的同级 `fleet_profile.local.json`），版本演进见 [Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

![单仓双域架构与五端分发拓扑](https://raw.githubusercontent.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/main/docs/assets/runtime-architecture-panorama.svg)

## 单仓双域架构与六项核心能力

仓库划分为**运行域**（`runtime/l0_core`、`l1_continuity`、`history`、`l2_interop`、`l3_meta` 与 `install.py`）与**科研域**（`runtime/axioms`、`template/skills/cae-axioms` 与 `template/skills/cae-writing`），由 AST 导入边界测试与总控核验器（`install.py --verify-charter`）强制检验单向依赖：

1. **受管区段工程规则（`R0–R11`）与受管斜杠命令**：规则由单一源模板 `template/rules/global_rules.tmpl` 按 **5 客户端 × 2 平台 × 2 模式 = 20 种组合**条件渲染，通过 `<!-- user-guard:managed:start/end -->` 受管区段合并；同时向 OpenCode 与 Claude Code 定向分发 5 份带受管注释标记的自定义斜杠命令（`/grill-me`、`/review`、`/clean-review`、`/peer-card`、`/self-check`），完整保留用户自建规则与同名无标记命令。
2. **轻量会话连续性钩子（`runtime/l1_continuity`）**：无 `PreToolUse` 工具拦截与自然语言启发式正则，权限边界交由各客户端原生沙箱执行；Antigravity（3 事件）、Codex（4 事件）与 Claude Code（4 事件）共用单入口 `uguard_hook.py`（DSH 与 OpenCode 采用客户端原生压缩），提供增量游标原话记录、压缩静默恢复、确定性未完成回复续接与进程隔离的历史归档触发。
3. **独立私人历史归档与只读增量盘点（`cae-history`）**：基于 Python 3.14 内置 `compression.zstd`、L0 单源只读 SQLite 临时快照（兼容 Codex 本地库与 OpenCode `opencode.db`）与本地 `sqlite3` FTS5 全文索引，将脱敏后的可读 Markdown 增量归档至个人云盘，提供严格只读时间窗口检索子命令 `since` 与双平台定时补扫。
4. **零上下文跨端选型卡与无状态跨端调度（`cae-interop`）**：用户未点名其他客户端时默认使用当前客户端原生能力；需要跨端时运行 `peer_agent.py --card` 生成离线 HTML 选型卡（标准输出严格小于 `200` 字节），支持 OpenCode 三大配额池点名简称（`gpt` / `openai`、`gemini` / `ultra`、`free`）与 `--standalone` 独立进程树自动清理，五端无头模式统一支持 `--preset clean` 零技能净室审查，并向 `.agents/subagent_receipts/` 写入完整答复与结构化回执。
5. **三维单向无环公理核验机器与学术技术写作（`cae-axioms`、`cae-writing`）**：`cae-axioms` 构建与运行域解耦的三维单向无环公理图（`1+5+6+2` 四环 **14 个学科扇区 × 4 条贯穿底线**、三级全序防倒灌、四态逻辑与常驻爆炸阻断、晚绑定离散求积载体以及分层可识别偏差、可测残差与全局 $C^0$ 连续参考空间）、带类型相继式推导图演算核（`check-ir`、`export-packet`）、五元十分册机制案例库、参考手册符号核验（`verify-references`）、文稿前提核对（`audit-doc`）、课题四节活档案核验（`audit-anchors`）及固定版本 Lean 4.36.0 `KernelAudit` 内核重放；`cae-writing` 提供审写分离流程与学术、工程双侧书面语基准。
6. **单向装配分发、双侧联动与总控核验（`runtime/l3_meta`、`install.py`）**：动态生成按端去重的子代理卡片（含 OpenCode V2 `Permission.Ruleset` 默认全拒与 `*.env` 读取保护）及 `opencode.json` 非破坏性 272K 限流解除配置，支持免 Lean 的 `--runtime-only` 离线自测，Windows 下默认联动可达 WSL 对侧，并提供只读全量核查（`--full-scan`）与八项总控核验（`--verify-charter`）。

## 四步安装与双侧一致核验

先通过 `uv python install 3.14` 准备独立用户态 Python 3.14（完整公理自测与内核重放另需 `elan toolchain install leanprover/lean4:v4.36.0`），在克隆的仓库根目录执行（WSL 与 Linux 将 `.\install.ps1` 换为 `bash ./install.sh`）：

```powershell
.\install.ps1 --probe-apps               # 1. 只读探测五客户端、CC Switch 与 Zotero MCP
.\install.ps1 --app all --dry-run --yes  # 2. 只读预演拟写入、迁移与退役清理清单
.\install.ps1 --app all --yes            # 3. 部署至用户主目录（Windows 默认自动联动可达 WSL）
.\install.ps1 --audit-upgrade            # 4. 零写入核查 Windows 与 WSL 双侧五端受管文件一致性
```

安装脚本仅更新用户主目录下的客户端配置路径，**不向日常业务课题仓库复制模板文件**。仅安装运行域（免装 Lean，跳过 `cae-writing` 与 `cae-axioms`）可附加 `--runtime-only`；仅操作本侧可附加 `--local-only`。

## Wiki 速查导航

| 页面 | 内容范围 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | Python 3.14 与 Lean 4.36.0 前提、五客户端分发目录与保护约定（含 `opencode.json` 归属追踪）、Windows 至 WSL 双侧联动、`--full-scan` 与 `cae-history` 云盘隔离、精确卸载 `--uninstall` |
| [日常课题工作流速查](日常课题工作流速查) | 课题四节活档案 `.cae/project_anchors.md`、五客户端能力与斜杠命令对照、`peer_agent.py --card` 选型卡与 OpenCode 点名路由、`cae_history.py since`、`cae-writing` 与 `cae-axioms` 用法及五项定量评测准则 |
| [架构机制与常见问题](架构机制与常见问题) | 单仓双域单向依赖、`CHARTER.md` 八项总控核验、轻量连续性钩子机制、十四扇区四环三维公理图与 Lean 4.36.0 反空洞重放、封版四阶审校与元思维自检及常见问题排查 |

## 仓库单源文档索引（`main` 分支）

- **项目首页与总纲**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md) · [`CHARTER.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHARTER.md) · [`AGENTS.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/AGENTS.md)
- **使用与专题指南**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md) · [`docs/author-inquiry-checklist.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/author-inquiry-checklist.md) · [`docs/axiom-machine-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/axiom-machine-guide.md) · [`docs/private-history.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/private-history.md) · [`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md) · [`docs/axiom-column/00-index-and-methodology.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/axiom-column/00-index-and-methodology.md) · [`docs/research-ip-checklist.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/research-ip-checklist.md)
- **四项受管技能与五份命令模板**：[`cae-interop`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-interop/SKILL.md) · [`cae-history`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-history/SKILL.md) · [`cae-writing`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-writing/SKILL.md) · [`cae-axioms`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-axioms/SKILL.md) · [`template/commands/`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/tree/main/template/commands)
- **交互式全貌与变更日志**：[运行域架构全貌](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/assets/runtime-architecture-panorama.html) · [三维公理图全貌](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/assets/axiom-machine-panorama.html) · [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)
- **学术引用与合规治理**：Concept DOI [10.5281/zenodo.24293507](https://doi.org/10.5281/zenodo.24293507) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff) · [`LEGAL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LEGAL.md) · [`SECURITY.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CODE_OF_CONDUCT.md)
