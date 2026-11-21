本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向科学计算、计算机辅助工程（CAE）、计算流体力学（CFD）、有限元分析（FEA）、偏微分方程（PDE）数值离散、高性能计算（HPC）与高可靠系统软件工程，为 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude` / `cc`）与 **DeepSeek Harness**（`dsh`）提供共用的全局工程规则（`R0–R11`）、会话生命周期钩子、`readonly-*` 只读审查子代理与命令行验证调度器 `cae_harness.py`。全仓仅依赖 Python 3.11+ 标准库，支持 Windows、WSL2 与 Linux；安装任意一个客户端即可独立使用，多客户端并存时可按专长协同完成数理推导、求解器编码与交叉审查。

> **维护约定**：本 Wiki 仅收录不随版本更替而失效的核心机制、操作速查与排障索引，不写具体版本号或时期性模型名称。当前动态模型配置见仓库 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/fleet_profile.json)，最新发版记录见 [Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

## 三步快速安装与体检

请先自行安装至少一个官方客户端并完成官方 OAuth 登录或配置模型厂商官方签发的按量 API Key，随后在克隆的本仓库根目录运行：

```powershell
# Windows 使用 python -B -X utf8；WSL2 与 Linux 改用 python3 -B -X utf8
python -B -X utf8 install.py --probe-apps        # 1. 只读探测已安装客户端、目录与双端状态
python -B -X utf8 install.py --dry-run --yes     # 2. 只读预览拟写入文件（零文件修改）
python -B -X utf8 install.py                     # 3. 同步配置到本机客户端用户目录
python -B -X utf8 install.py --audit-upgrade     # 4. 校验对齐状态（summary.all_aligned）与 ABI 风险
```

安装完成后，打开任意业务或科研代码仓库直接对话即可使用，无需向课题仓库复制任何配置文件。若同时使用 Windows 与 WSL2，请在两侧分别执行一次同步与体检。

## Wiki 速查导航

| 页面 | 涵盖内容 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | 四客户端同步目录、自定义规则尾段保留、外部工具安全边界、纯按量 API 选型与 `ccswitch_admin.py` 切卡、按托管文件精确卸载 |
| [日常课题工作流速查](日常课题工作流速查) | 主窗口与后台无头分工、P0 点名锁定与五类动态角色槽位、`--isolation` 四级隔离、`<ticket_id>_card.md` 极简确认、压缩恢复与 `L1–L4` 验收等级 |
| [架构机制与常见问题](架构机制与常见问题) | 固定代码与 `fleet_profile.json` 分离、双工作区识别、四阶段事件钩子、`check-grounding --strict` 词法核验与常见门禁排障 |

## 仓库权威文档索引（`main` 分支单源维护）

- **快速上手与完整概览**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md)
- **PDE 算例闭环与 14 项票据明细定义**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md)
- **钩子底层分工、预算公式与路由细节**：[`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md)
- **调度器与上游维护规程**：[`cae-harness/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/cae-harness/SKILL.md) · [`fleet-evolve/SKILL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/user-guard/skills/fleet-evolve/SKILL.md)
- **开源许可与学术引用**：[`LICENSE`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LICENSE) · [`NOTICE`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/NOTICE) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff)