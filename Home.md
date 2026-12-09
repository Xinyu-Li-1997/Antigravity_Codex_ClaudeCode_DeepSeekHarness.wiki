本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向科学计算、计算机辅助工程（CAE）、计算流体力学（CFD）、有限元分析（FEA）、偏微分方程（PDE）数值求解器、高性能计算（HPC）及高可靠系统软件工程，为 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude`）与 **DeepSeek Harness**（`dsh`）提供统一维护的工程规则、单入口生命周期钩子、跨客户端协作驱动、静态校验脚本与多机云盘只读导出模块。

核心实现仅依赖 Python 3.11+ 标准库，支持 Windows、WSL2 与 Linux（可选调用本机 Lean 4 编译器执行零 Mathlib 内核校验）。**安装任一客户端即可独立推进日常课题研发**；同时配置多个客户端时，可按需调用异源模型开展独立审查或协作。

> **维护约定**：本 Wiki 提供跨客户端操作速查、五层模块导览与常见问题索引，不硬编码插件版本号或特定时期的模型名称。当前角色与能力基线见仓库 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/fleet_profile.json)（本机私有覆盖存放于不进 Git 的同级 `fleet_profile.local.json`），版本变更记录见 [Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

![多客户端日常研发总览](https://raw.githubusercontent.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/main/docs/assets/user-panorama-overview.svg)

## 核心功能与五层单向结构（`L4 -> L3 -> L2 -> L1 -> L0`）

全仓 Python 模块自顶向下按 `L4 -> L3 -> L2 -> L1 -> L0` 建立单向无环依赖（由 AST 静态测试校验导入方向），同步至用户主目录后提供六项能力：

1. **受管围栏工程规则（`R0–R11`）**：按客户端能力自动裁剪，通过 `<!-- user-guard:managed:start/end -->` 围栏合并，完整保留用户自定义前置与后置规则。
2. **单入口生命周期钩子与文件沙箱（L2 / L0）**：Antigravity（4 事件）、Codex（5 事件）与 Claude Code（5 事件）共用单入口 `uguard_hook.py`，承担读写禁区与高危命令拦截（`guards`）、≤ 8,000 字符三源压缩上下文恢复（`memory`）及云盘增量导出（`mirror`）；DeepSeek Harness 依托内置 `native_file_sandbox` 与离线静态校验脚本运行。
3. **内置只读审查代理与按端去重协作卡片（L3）**：由 `template/_shared/agents_spec.json` 统一生成三张 `readonly-*` 只读代理与指向其余三端的 `peer-*` 协作卡片（自动剔除同端自调冗余卡片）。
4. **跨客户端协作调度器（`peer_agent.py`，L3）**：直接复用本机已登录账号（不伪造临时 HOME 目录，调用 Claude 不附加 `--bare`），支持动态口语模型简称解析、`--preset <review|clean|work|interactive>` 四档预设、`UGUARD_PEER_DEPTH=1` 单层调用深度限制与 `.agents/subagent_receipts/` 原子 JSON 回执。
5. **通用静态校验与多机云盘只读导出（L1 / L4）**：跨四端与 CI 通用的 `coverage_gate.py`（算例矩阵、批次血缘与非空白图校验）、`release_gate.py`（发版前版本一致性与远端跨平台 CI 校验）、`cae_harness.py check-grounding`（文档事实排版与 `.tex` 论文改稿科学数值及定理量词守恒校验），以及 `discover-models` 模型探测与 `sync-mirror` 云盘会话摘要导出。
6. **按需专项技能（L1 / L4，零常驻钩子）**：`cae-writing`（三阶段物理隔离写作流程与学术/软件技术文档双侧语体基准）、`cae-axioms`（冻结保护的带类型相继式核验、有限模型求值、双档状态机与可选纯核 Lean 4 编译）以及仅留本配置仓库使用的 `fleet-evolve`。

## 四步安装与对齐核验

安装至少一个官方客户端并完成登录或 API Key 配置后，在克隆的本仓库根目录运行（Windows 使用 `python -B -X utf8`，WSL2 与 Linux 使用 `python3 -B -X utf8`）：

```powershell
python -B -X utf8 install.py --probe-apps        # 1. 只读探测本机客户端、配置路径与双环境状态
python -B -X utf8 install.py --dry-run --yes     # 2. 只读预览拟写入文件与保留项（零磁盘修改）
python -B -X utf8 install.py                     # 3. 同步至本机客户端用户目录
python -B -X utf8 install.py --audit-upgrade     # 4. 核查配置对齐状态、能力基线与 ABI 兼容性
```

安装脚本仅更新用户主目录下的客户端配置路径，**无需向日常业务课题仓库复制任何模板文件**。同时在 Windows 与 WSL2 中开展研发时，需在两侧分别同步；Codex 首次配置钩子后，在交互终端执行一次 `/hooks` 确认信任哈希。

## Wiki 速查导航

| 页面 | 内容范围 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | 四客户端分发目录、受管围栏与 `fleet_profile.local.json` 保留、双轨审计输出、`ccswitch_admin.py` 供应商卡片切换、多机云盘同步隔离及 `install.py --uninstall` 精确卸载 |
| [日常课题工作流速查](日常课题工作流速查) | 四客户端内置斜杠命令与技能激活对照表、课题三行基准声明（`.cae/project_anchors.md`）、`peer_agent.py` 四档预设、`coverage_gate.py` 与 `check-grounding` 用法及汇报证据分级 |
| [架构机制与常见问题](架构机制与常见问题) | `L4 -> L3 -> L2 -> L1 -> L0` 五层单向依赖、四级公开文档结构、单入口 `uguard_hook.py` 事件机制、`cae-axioms` 形式化核验状态机与常见问题排查 |

## 仓库单源文档索引（`main` 分支）

- **T0 仓库首页**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md)
- **T1 使用指南**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md)（含四客户端命令矩阵与二维可压缩 Euler 有限体积求解器完整示例）
- **T2 架构与运维**：[`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md) · [`template/user-guard/README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/README.md)
- **T3 规则与技能**：[`AGENTS.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/AGENTS.md) · [`cae-harness/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/SKILL.md) · [`cae-writing/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-writing/SKILL.md) · [`cae-axioms/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-axioms/SKILL.md) · [`fleet-evolve/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/fleet-evolve/SKILL.md) · [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)
- **学术引用与合规治理**：Concept DOI [10.5281/zenodo.24293507](https://doi.org/10.5281/zenodo.24293507) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff) · [`LEGAL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LEGAL.md) · [`SECURITY.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CODE_OF_CONDUCT.md)