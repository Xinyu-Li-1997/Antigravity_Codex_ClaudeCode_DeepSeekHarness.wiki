本仓库 `Antigravity_Codex_ClaudeCode_DeepSeekHarness` 面向软件工程、形式化推导与科学计算研发，统一提供 **Google Antigravity**（`agy`）、**OpenAI Codex**（`codex`）、**Claude Code**（`claude`）、**DeepSeek Harness**（`dsh`）与 **OpenCode**（`opencode`）五客户端对称配置（支持 Windows、WSL 2 与 Linux）。

运行期配置分发、会话恢复、历史归档、跨客户端调度与形式核验辅助模块全部基于 **Python 3.14+ 纯标准库**（直接调用内置 `compression.zstd`、`sqlite3` 与 `tomllib`，零第三方软件包依赖）；形式化推导前提核验配套固定版本 **Lean 4.36.0** 标准库 `Init` 与内置 [`KernelMetaAudit.lean`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-axioms/lean/KernelMetaAudit.lean)。**配置任一客户端即可独立主持日常课题研发**；同时配置多个客户端时，可按需通过离线选型卡调用其他客户端开展独立只读审查或限域协作。

> **维护约定**：本 Wiki 提供五客户端操作速查、六包分层导览与常见问题索引，具体协议细则以 `main` 分支基准文档为准，不在多处重复抄写易过期的动态统计计数。当前模型净窗口与默认选型见 [`fleet_profile.json`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-interop/fleet_profile.json)（本机私有覆盖写入未纳入版本控制的同级 `fleet_profile.local.json`），版本演进见 [`VERSION`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/VERSION)、[Releases](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/releases) 与 [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)。

![多客户端研发配置、形式化前提核验与构造性计算验证流程](https://raw.githubusercontent.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/main/docs/assets/runtime-architecture-panorama.svg)

## 三层治理结构与六项核心模块

仓库在 `runtime/` 下组织为六个单向无环依赖的平铺子包（`l0_core`、`l1_continuity`、`history`、`l2_interop`、`axioms`、`l3_meta`），配合 `template/` 下的五项按需技能与四张隔离只读角色卡片，由抽象语法树（Abstract Syntax Tree，简称 AST）导入边界测试与总纲核验器（`install.py --verify-charter`）静态校验分层边界：

1. **受管全局规则与主会话统筹职责边界（`template/rules/global_rules.tmpl`）**：按 5 客户端 × 2 平台 × 2 模式共 20 种组合条件渲染（每份不超过 `2,560` 字节，无跨端工具名混入，不注入任何自定义斜杠命令）。规则明确主会话专注现场核查、方案统筹、分片调度与原文件行号及退出码复核；凡大文件或跨模块修改、重型编译回归及超过 `2` 轮未收敛的调试循环，统一拆为不超过目标模型 `40%` 有效净窗口的短分片交子代理执行，禁止主会话亲自反复试改代码或直读长日志挤占主窗口。
2. **三事件非阻塞连续性恢复钩子（`runtime/l1_continuity`）**：不注册 `PreToolUse` 工具拦截与自然语言启发式正则；Antigravity、Codex 与 Claude Code 共用 `uguard_hook.py`（DSH 与 OpenCode 使用客户端原生上下文压缩），首轮按需单次读取 `.cae/project_anchors.md` 四节课题基准文件（优先完整保留后三节），在上下文压缩或高水位恢复时提供本会话用户原话、污染或否决回执置顶告警及主会话统筹职责提醒，日常未压缩轮次保持零额外上下文开销。
3. **脱敏会话历史归档与分页检索（`runtime/history`，`cae-history`）**：基于 L0 只读 SQLite 临时快照（兼容 Codex 本地库与 OpenCode `opencode.db`）、内置 `compression.zstd` 流式解压与本机 SQLite FTS5 全文检索索引，独立维护本机采集（`local_capture_ok`）、按递增批次序号判定的检索索引（`local_index_ok`）与可选私人云盘同步（`cloud_sync_status`），提供最新活动优先的 `since --cwd --cursor` 游标分页查询及系统定时增量采集。
4. **可用模型核对、分片体积校验与回执引用行号核验（`runtime/l2_interop`，`cae-interop`）**：实时核对本机 `agy models`、`opencode models` 与客户端已配置推理挡位；通过 `slice_budget.py` 校验 `<= 40%` 有效净窗口与文件原始字节上限（常规 `240 KiB`、`--audit` 审查 `120 KiB`、单轮并发子任务 `<= 6`）；由 `peer_agent.py` 提供小于 `200` 字节标准输出的离线 HTML 选型卡与单层防派生跨端调度，并经 `r6_verify.py` 逐处核对子任务回执引用的原文件精确行号区间。
5. **零领域词典的形式化前提核验（`runtime/axioms`，`cae-axioms`）**：不预置特定学科静态词表，与运行期调度包零交叉导入。在固定版本 Lean 4.36.0 `Init` 与 `KernelMetaAudit.lean` 下执行原生解析器语法白名单扫描、受限上下文结构体 `Ctx` 与非退化模型约束 `ND(c)` 检查、全新临时目录纯源码重编与 `trustLevel = 0` 内核重放，按矛盾阻断优先序输出命题诊断状态 `claim_status` 与已提交补充前提合取子句逐项不可删减性分级 `delta_status`，配套语法树级标识符一对一匿名化（`anonymize`）、工作区外五文件 SHA-256 锁定摘要（`lock-project`）与四节课题基准检查（`audit-anchors`）。
6. **两级构造性计算验证、据实写作与无损自更新（`cae-numerical`、`cae-writing`、`runtime/l3_meta`）**：`cae-numerical` 与 `cae-writing` 为零脚本按需方法论技能，将一般构造性计算的未缩放原问题独立终验、参考证据独立性及全周期资源计量底线，同不等式约束、精确有理代数、参数延拓及连续算子离散四类附加结构专项检验和按证据层级签发的技术写作分离；`runtime/l3_meta` 提供无清单环境冲突保护、按历史 SHA-256 回收未改动旧文件、Windows 至 WSL 双侧联动、只读上游环境适配核查（`--full-scan`）与确定性静态可缩放矢量图形（SVG）流程图导出。

## 快速安装与双侧一致性核查

先准备独立用户态 Python 3.14（完整模式与内核重放另需固定版本 Lean 4.36.0），在克隆的仓库根目录执行（Linux 与 WSL 将 `.\install.ps1` 换为 `bash ./install.sh`）：

```powershell
.\install.ps1 --probe-apps               # 1. 只读探测五客户端、CC Switch 与 Zotero MCP
.\install.ps1 --app all --dry-run --yes  # 2. 零写入预演拟写入、保留与历史受管文件回收清单
.\install.ps1 --app all --yes            # 3. 部署至用户主目录（Windows 默认联动可达 WSL）
.\install.ps1 --audit-upgrade            # 4. 零写入核对双侧五端受管配置一致性
```

安装脚本仅更新用户主目录下的客户端配置路径，**无需向日常业务课题仓库复制模板文件**。仅部署运行期规则、钩子与 `cae-interop`、`cae-history` 两项技能（无需安装 Lean）可附加 `--runtime-only`；跳过 Zotero MCP 自动补齐可附加 `--no-zotero`；仅在当前系统单侧执行可附加 `--local-only`。

## Wiki 速查导航

| 页面 | 内容范围 |
| --- | --- |
| [安装同步与接口配置](安装同步与接口配置) | Python 3.14 与 Lean 4.36.0 环境准备、五客户端分发目录与宿主保护边界、课题三项初始化要点、`--full-scan` 上游环境适配核查、`cae-history` 云盘隔离与精确卸载 `--uninstall` |
| [日常课题工作流速查](日常课题工作流速查) | 四节课题基准 `.cae/project_anchors.md`、五客户端完整用法速查表、主会话分片边界与 `slice_budget.py` 及 `r6_verify.py`、`peer_agent.py --card`、`cae-history` 游标检索、`cae-axioms`、`cae-numerical` 两级验证与 `cae-writing` |
| [架构机制与常见问题](架构机制与常见问题) | `runtime/` 六包单向依赖、`CHARTER.md` 八项总纲核验、三事件非阻塞连续性恢复钩子、零领域词典 Lean 4.36.0 `KernelMetaAudit.lean` 前提核验、封版前四阶审校与单点语义变异测试及常见问题排查 |

## 仓库基准文档索引（`main` 分支）

- **项目首页、总纲与版本基准**：[`README.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/README.md) · [`CHARTER.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHARTER.md) · [`AGENTS.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/AGENTS.md) · [`VERSION`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/VERSION)
- **使用与专题指南**：[`docs/workflow-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/workflow-guide.md) · [`docs/axiom-machine-guide.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/axiom-machine-guide.md) · [`docs/private-history.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/private-history.md) · [`docs/architecture-and-hooks.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/architecture-and-hooks.md) · [`docs/author-inquiry-checklist.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/author-inquiry-checklist.md) · [`docs/research-ip-checklist.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/research-ip-checklist.md)
- **五项受管技能与计算验证参考**：[`cae-interop`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-interop/SKILL.md) · [`cae-history`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-history/SKILL.md) · [`cae-axioms`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-axioms/SKILL.md) · [`cae-numerical`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-numerical/SKILL.md) · [`verification-baseline.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-numerical/references/verification-baseline.md) · [`cae-writing`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/template/skills/cae-writing/SKILL.md)
- **确定性静态架构图与变更日志**：[多客户端架构与验证流程图](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/assets/runtime-architecture-panorama.svg) · [形式化前提核验流程图](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/docs/assets/axiom-machine-panorama.svg) · [`CHANGELOG.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CHANGELOG.md)
- **学术引用与合规治理**：Concept DOI [`10.5281/zenodo.24293507`](https://doi.org/10.5281/zenodo.24293507) · [`CITATION.cff`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CITATION.cff) · [`LEGAL.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/LEGAL.md) · [`SECURITY.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/SECURITY.md) · [`CONTRIBUTING.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](https://github.com/Xinyu-Li-1997/Antigravity_Codex_ClaudeCode_DeepSeekHarness/blob/main/CODE_OF_CONDUCT.md)
