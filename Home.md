本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向科学计算、计算机辅助工程（CAE）、计算流体力学（CFD）、有限元分析（FEA）、偏微分方程（PDE）数值求解器、高性能计算（HPC）及高可靠系统软件研发，统一适配 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude`）与 **DeepSeek Harness**（`dsh`）。

全部运行期脚本基于单一基线 **Python 3.14+ 纯标准库**（直接复用内置 `compression.zstd`、`sqlite3` 与 `tomllib`，零第三方 pip 依赖），支持 Windows、WSL 2 与 Linux；科研域公理核验配套固定版本 **Lean 4.36.0** 内置 `Init` 内核重放。**安装任一客户端即可独立主持日常课题研发**；同时配置多个客户端时，可按需通过零上下文选型卡调用异源模型开展独立审查或协作。

> **维护约定**：本 Wiki 提供跨客户端操作速查、单仓双域导览与常见问题索引，细则以 `main` 分支基准文档为准，不重复记录历史版本号与静态日期。当前角色与模型基线见仓库 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-interop/fleet_profile.json)（本机私有配置文件存放于不进 Git 的同级 `fleet_profile.local.json`），版本演进见 [Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

![单仓双域架构与四端分发拓扑](https://raw.githubusercontent.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/main/docs/assets/runtime-architecture-panorama.svg)

## 单仓双域架构与六项核心能力

仓库划分为**运行域**（`runtime/l0_core`、`l1_continuity`、`history`、`l2_interop`、`l3_meta` 与 `install.py`）与**科研域**（`runtime/axioms`、`template/skills/cae-axioms` 与 `template/skills/cae-writing`），由 AST 导入边界测试与总控核验器（`install.py --verify-charter`）强制检验单向依赖：

1. **受管区段工程规则（`R0–R11`）**：由单一非 Markdown 源模板 `template/rules/global_rules.tmpl` 按 `4 客户端 × 2 平台 × 2 模式` 条件渲染，通过 `<!-- user-guard:managed:start/end -->` 受管区段合并，完整保留用户自定义规则。
2. **轻量会话连续性钩子（`runtime/l1_continuity`）**：移除 `PreToolUse` 工具拦截与自然语言猜题正则，权限边界回归各客户端原生沙箱；Antigravity（3 事件）、Codex（4 事件）与 Claude Code（4 事件）共用单入口 `uguard_hook.py`，提供单遍增量游标原话记录、压缩静默恢复、确定性未完成回复与 Antigravity 漏发 `ask_question` 卡片单次续接，以及进程隔离的历史归档触发。
3. **独立私人历史归档与只读增量盘点（`cae-history`）**：基于 Python 3.14 内置 `compression.zstd` 与本地 `sqlite3` FTS5 全文索引，将脱敏后的可读 Markdown 增量归档至个人云盘（支持虚拟挂载盘安全覆写与离线只读 `offline_reason` 诊断），并提供严格只读时间窗口检索子命令 `since` 与双平台定时补扫。
4. **零上下文跨端选型卡与无状态跨端调度（`cae-interop`）**：用户未点名其他客户端时默认使用当前客户端原生能力；需要跨端时运行 `peer_agent.py --card` 生成离线 HTML 选型卡（标准输出小于 `200` 字节），按模型 `supported_efforts` 动态联动推理挡位（含 `persistent`），以纯只读 SQLite 临时副本识别 CC Switch 卡片；四端无头后台调用统一实行单次无状态原子隔离（不留 `--resume` 续接入口，不污染客户端对话列表与 `cae-history`），并向 `.agents/subagent_receipts/` 写入流式日志、完整答复与结构化回执。
5. **受控术语公理核验机器与学术技术写作（`cae-axioms`、`cae-writing`）**：`cae-axioms` 集成纯函数式带类型相继式推导图演算核（`check-ir`、`export-packet`，支持端口 α-全等拼装、前提赤字 $\Delta_{\mathrm{deficit}}$ 清算、降格相继式与 `declared_finite_model` 声明式有限反模型求值）、十四级防早绑开放端口多态词表（79 条概念，含 75 条现役与 4 条 `X` 禁用词）、Schema v2 五元八分册机制库（66 条基线案例与 8 篇形式规格汇编 `docs/axiom-column/`）、文稿前提核对（`audit-doc`）、课题四节活档案核验（`audit-anchors`）及固定版本 Lean 4.36.0 内核重放（181 条公开定理、45 个结构体与可选外部 `--target`）；`cae-writing` 提供审写分离流程与学术、工程双侧书面语基准。
6. **单向装配分发、双侧联动与总控核验（`runtime/l3_meta`、`install.py`）**：动态生成按端去重的子代理卡片，Windows 下安装、卸载与 `--audit-upgrade` 默认联动可达的 WSL 对侧（支持 `--local-only`），并提供只读版本配置核查（`--full-scan`）与八项总控核验（`--verify-charter`）。

## 四步安装与双侧一致核验

先通过 `uv python install 3.14` 准备独立用户态 Python 3.14（不影响系统或 Conda 环境），在克隆的仓库根目录执行（WSL 与 Linux 将 `.\install.ps1` 换为 `./install.sh`）：

```powershell
.\install.ps1 --probe-apps            # 1. 只读探测四客户端、CC Switch 与 Zotero MCP
.\install.ps1 --app all --dry-run --yes  # 2. 只读预演拟写入、迁移与清理清单
.\install.ps1 --app all --yes         # 3. 同步至用户主目录（Windows 默认自动联动可达 WSL）
.\install.ps1 --audit-upgrade         # 4. 零写入核查 Windows 与 WSL 双侧受管文件一致性
```

安装脚本仅更新用户主目录下的客户端配置路径，**不向日常业务课题仓库复制模板文件**。仅安装运行域（跳过 `cae-writing` 与 `cae-axioms`）可附加 `--runtime-only`；仅操作本侧可附加 `--local-only`。

## Wiki 速查导航

| 页面 | 内容范围 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | Python 3.14 前提、四客户端分发目录与保护约定、Windows 至 WSL 双侧联动、CC Switch 只读诊断与 `--full-scan`、`cae-history` 云盘隔离与定时补扫、精确卸载 `--uninstall` |
| [日常课题工作流速查](日常课题工作流速查) | 课题四节活档案 `.cae/project_anchors.md`、四客户端命令与四项技能激活对照、`peer_agent.py --card` 选型卡与四档预设、`cae_history.py since` 按需重整、`cae-writing` 与 `cae-axioms` 用法及验收证据分级 |
| [架构机制与常见问题](架构机制与常见问题) | 单仓双域单向依赖、`CHARTER.md` 八项总控核验、轻量连续性钩子机制、显式多态公理与 Lean 4.36.0 内核重放、封版 `L0–L2E` 审校规程及常见问题排查 |

## 仓库单源文档索引（`main` 分支）

- **项目首页与总纲**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md) · [`CHARTER.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHARTER.md) · [`AGENTS.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/AGENTS.md)
- **使用与专题指南**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md) · [`docs/private-history.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/private-history.md) · [`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md) · [`docs/axiom-column/00-index-and-methodology.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/axiom-column/00-index-and-methodology.md) · [`docs/research-ip-checklist.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/research-ip-checklist.md)
- **四项现役受管技能**：[`cae-interop`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-interop/SKILL.md) · [`cae-history`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-history/SKILL.md) · [`cae-writing`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-writing/SKILL.md) · [`cae-axioms`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-axioms/SKILL.md)
- **交互式全貌与变更日志**：[运行域与全仓架构全貌](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/assets/runtime-architecture-panorama.html) · [公理机器全貌](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/assets/axiom-machine-panorama.html) · [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)
- **学术引用与合规治理**：Concept DOI [10.5281/zenodo.24293507](https://doi.org/10.5281/zenodo.24293507) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff) · [`LEGAL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LEGAL.md) · [`SECURITY.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CODE_OF_CONDUCT.md)
