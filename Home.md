本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向科学计算、计算机辅助工程（CAE）、计算流体力学（CFD）、有限元分析（FEA）、偏微分方程（PDE）数值求解器、高性能计算（HPC）及高可靠系统软件工程，为 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude`）与 **DeepSeek Harness**（`dsh`）提供共用的全局工程规则（`R0–R11`）、确定性会话生命周期钩子、`readonly-*` 只读审查代理、跨客户端验证脚本 `cae_harness.py` 与按需公理审查技能 `cae-axioms`（含可选零 Mathlib 纯核 Lean 4 真内核校验）。

核心脚本与校验仅依赖 Python 3.11+ 标准库，支持 Windows、WSL2 与 Linux。安装任意单个客户端即可独立使用；同时配置多个客户端时，可按任务分工跨客户端协同。

> **维护约定**：本 Wiki 仅收录相对稳定的操作速查、机制总览与排障索引，不硬编码插件版本号或时期性模型名称。当前动态角色配置见仓库 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/fleet_profile.json)，最新发版记录见 [Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

## 四步安装与配置核验

先安装至少一个官方客户端并完成官方 OAuth 登录或配置厂商 API Key，随后在克隆的本仓库根目录运行安装脚本（Windows 使用 `python -B -X utf8`，WSL2 与 Linux 使用 `python3 -B -X utf8`）：

```powershell
python -B -X utf8 install.py --probe-apps        # 1. 只读探测本机客户端、配置路径与 Windows/WSL2 状态
python -B -X utf8 install.py --dry-run --yes     # 2. 只读预览拟写入文件（零磁盘修改）
python -B -X utf8 install.py                     # 3. 确认后同步至本机客户端用户目录
python -B -X utf8 install.py --audit-upgrade     # 4. 核查配置漂移、双环境对齐状态及 ABI 风险
```

安装脚本仅写入用户主目录下的客户端配置路径，不会向课题或业务仓库写入任何文件。若同时在 Windows 与 WSL2 中开发，需在两侧分别执行同步与核验。

## Wiki 速查导航

| 页面 | 涵盖内容 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | 四客户端同步目录、自定义规则尾段保留、外部工具安全边界、CC Switch 配置切换与按托管文件名精确卸载 |
| [日常课题工作流速查](日常课题工作流速查) | 主会话与后台隔离分工、显式指定与动态角色选路、`read-plan` 分片阅读、`cross-check` 与 `reconcile` 机械对账、`--isolation` 四级隔离、双压缩助手归档回读、长稿防截断分块、按需公理审查及 `L1–L4` 证据等级 |
| [架构机制与常见问题](架构机制与常见问题) | 四级文档受众分层与 `--doc-hygiene` 守卫、双工作区识别、四阶段共有钩子（含双压缩助手归档、单回合高频压缩熔断与对称实证守卫）、`cae-axioms` 状态机、配置仓库维护模式与常见排障 |

## 仓库分层文档索引（`main` 分支单点维护）

- **T0 入口总览**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md)（快速上手、风险防护、日常与维护对话示例）
- **T1 日常指南**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md)（分工策略、大仓库分片阅读、Euler HLLC 闭环示例、长稿分块与 `L1–L4` 矩阵）
- **T2 架构与运维**：[`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md) · [`template/user-guard/README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/README.md)
- **T3 契约与日志**：[`cae-harness/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/SKILL.md) · [`cae-writing/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-writing/SKILL.md) · [`cae-axioms/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-axioms/SKILL.md) · [`fleet-evolve/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/fleet-evolve/SKILL.md) · [`AGENTS.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/AGENTS.md) · [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)
- **学术引用与长期归档**：Concept DOI [10.5281/zenodo.24293507](https://doi.org/10.5281/zenodo.24293507) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff) · [`.timestamps/README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/.timestamps/README.md)
- **法律合规、安全披露与社区治理**：[`LEGAL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LEGAL.md) · [`SECURITY.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CODE_OF_CONDUCT.md) · [`NOTICE`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/NOTICE)
