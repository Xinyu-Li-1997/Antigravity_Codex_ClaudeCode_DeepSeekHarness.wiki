本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向科学计算、计算机辅助工程（CAE）、计算流体力学（CFD）、有限元分析（FEA）、偏微分方程（PDE）数值求解器、高性能计算（HPC）及高可靠系统软件工程，为 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude`）与 **DeepSeek Harness**（`dsh`）提供统一的工程规则、后台安全护航、只读审查代理、跨客户端离线核验工具及按需专项技能。

核心脚本与校验仅依赖 Python 3.11+ 标准库，支持 Windows、WSL2 与 Linux（可选调用本机 Lean 4 编译器做零 Mathlib 纯核验签）。**安装任意单个客户端即可独立使用**；同时配置多个客户端时，可按任务分工跨客户端协同。

> **维护约定**：本 Wiki 仅收录相对稳定的操作速查、架构总览与排障索引，不硬编码插件版本号或时期性模型名称。当前动态角色配置见仓库 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/fleet_profile.json)（个人私有覆盖放入不进 Git 的同级 `fleet_profile.local.json`），最新发版记录见 [Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

## 总体架构与六大能力速览

整体采用**同端走宿主原生能力、跨端走确定性无头调度**的分工原则，分为三层：固定安全与离线工具底座、动态配置与本机私有覆盖层、按端裁剪分发产物层。同步后获得以下六类能力：

1. **共用工程规则（`R0–R11`）**：同步后自动加载，按客户端能力裁剪并保留个人自定义规则尾段。
2. **后台安全护航**：Antigravity、Codex、Claude Code 三端运行单入口生命周期钩子 `uguard_hook.py`（每事件 1 进程，默认 `advisory` 温和交接提醒）；DeepSeek Harness 依托原生文件沙箱与外部快照兜底。
3. **三端同源只读代理（`readonly-reader` / `readonly-auditor` / `readonly-collaborator`）**：由 `template/_shared/agents_spec.json` 统一语义契约，同端免票据直接放行，严禁修改文件或运行测试。
4. **跨端无头调度与四项纯离线工具（`cae-harness`）**：支持 P0 点名锁端、四级正交隔离（`--isolation`）、白名单编码门禁（`gate`），以及纯离线 `read-plan`、`cross-check`、`reconcile` 与 `check-grounding --strict --doc-hygiene`。
5. **两项零常驻钩子按需技能**：`cae-writing`（按体裁提供论文、专著、报告与审稿回复规范）与 `cae-axioms`（四层无环公理分册、通用/科学计算双档硬状态机、纯核 Lean 4 真内核校验与净室 `packet_replay`）。
6. **安装体检与配套运维**：`install.py` 多端同步与双轨体检、Claude 可选 `ccswitch_admin.py` 与本地回环路由，以及仅留本仓库的上游维护技能 `fleet-evolve`。

## 四步安装与配置核验

先安装至少一个官方客户端并完成官方 OAuth 登录或配置厂商 API Key，随后在克隆的本仓库根目录运行安装脚本（Windows 使用 `python -B -X utf8`，WSL2 与 Linux 使用 `python3 -B -X utf8`）：

```powershell
python -B -X utf8 install.py --probe-apps        # 1. 只读探测本机客户端、配置路径与 Windows/WSL2 状态
python -B -X utf8 install.py --dry-run --yes     # 2. 只读预览拟写入文件（零磁盘修改）
python -B -X utf8 install.py                     # 3. 确认后同步至本机客户端用户目录
python -B -X utf8 install.py --audit-upgrade     # 4. 核查配置漂移、四端能力矩阵、双环境对齐与 ABI 风险
```

安装脚本仅写入用户主目录下的客户端配置路径，不向课题或业务仓库写入文件，也不向普通宿主下发 `fleet-evolve`。同时在 Windows 与 WSL2 中开发时，须在两侧分别同步；Codex 首次安装单入口钩子后，在交互终端执行一次 `/hooks` 确认信任哈希。

## Wiki 速查导航

| 页面 | 涵盖内容 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | 四客户端同步目录、个人规则与 `fleet_profile.local.json` 保留、双轨体检建议码、CC Switch 安全切卡与本地路由、交接策略切换及按托管文件名精确卸载 |
| [日常课题工作流速查](日常课题工作流速查) | 同端原生编排与 `cae-harness` 外部无头分工、四客户端原生模式速查、四级隔离、`read-plan`/`cross-check`/`reconcile` 全流程、白名单 `gate`、压缩恢复、按需写作与公理审查及 `L1–L4` 证据等级 |
| [架构机制与常见问题](架构机制与常见问题) | 三层架构与公理防自改写边界、四级文档治理、三端单入口 `uguard_hook.py` 与 DSH 原生沙箱、离线核验与 `cae-axioms` 状态机、上游维护审批节点及常见排障 |

## 仓库分层文档索引（`main` 分支单点维护）

- **T0 入口总览**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md)（总体架构、六大模块、安装上手与日常典型用法）
- **T1 日常指南**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md)（子代理二选一、四客户端原生模式、大仓库分片阅读、Euler HLLC 闭环示例、长稿分块与 `L1–L4` 矩阵）
- **T2 架构与运维**：[`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md) · [`template/user-guard/README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/README.md)
- **T3 契约与日志**：[`cae-harness/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/SKILL.md) · [`cae-writing/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-writing/SKILL.md) · [`cae-axioms/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-axioms/SKILL.md) · [`fleet-evolve/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/fleet-evolve/SKILL.md) · [`AGENTS.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/AGENTS.md) · [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)
- **学术引用与长期归档**：Concept DOI [10.5281/zenodo.24293507](https://doi.org/10.5281/zenodo.24293507) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff) · [`.timestamps/README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/.timestamps/README.md)
- **法律合规、安全披露与社区治理**：[`LEGAL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LEGAL.md) · [`SECURITY.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CODE_OF_CONDUCT.md) · [`NOTICE`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/NOTICE)
