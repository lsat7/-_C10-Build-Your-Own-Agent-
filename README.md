# C10 Build Your Own Agent — lsa 交付包

> 挑战 ID：ch-20260717031601-4cwlrx ｜ 作者：lsa ｜ 构建日期：2026-11-30 ｜ 最后更新：2026-12-01
> 仓库：https://github.com/lsat7/-_C10-Build-Your-Own-Agent-

本目录是 lsa 的长期智能体系统快照：纯 Markdown 驱动，无专有平台依赖，可直接复制到一个空文件夹继续使用。系统把 C1–C9 的真实工作日志作为 L1/L2 素材，把重复做法抽象成 6 个可调用 Skill，并用 KSTAR 循环把每次使用变成可积累的经验。

## 当前版本摘要

| 指标 | 数值 |
|---|---|
| 交付文件 | 40 个 |
| 必交项 | 7 项 + `AGENT.md` + `AAR.md` |
| 可用 Skill | 6 个，均有使用次数、最近效果、迭代记录 |
| 使用场景 | 10 个，跨度 59 天（2026-10-03 ~ 2026-12-01） |
| 证据文件 | 12 个（历史日志摘录、终端回显、Skill×evidence、时间线） |
| Demo | 18 幕，90.06 秒，1280×720，H.264 |
| 卫生检查 | 0 空文件、0 汉字姓名、0 占位符 |

## 系统一眼看懂

| 层 | 入口 | 作用 |
|---|---|---|
| Interface | `AGENT.md` | 用户只跟它对话；它负责加载身份、工具、记忆与 Skill |
| Tool | `config/tools.md` | 5 个核心工具 + 2 个按需服务，记录失败模式 |
| Loop | `AGENT.md` 第 3 节 + `logs/` | K → S → T → Â → R̂ → A → R → ΔR → Update |
| Skill | `lsa_C10_skills/` | 6 个可复用行动计划，带生命周期与证据 |
| Memory | `memory/` + `config/` | L1 原始输入、L2 KSTAR 经验、L3 Skill 指针、L4 身份/工具 |

## 一键理解

- 主配置：`AGENT.md`（每次使用时先读它）
- 身份与工具：`config/identity.md`、`config/tools.md`
- 记忆四层：`memory/L1_raw/`、`memory/L2_episodes/`、`memory/L3_skills/`（L3 指针，规范库在 `lsa_C10_skills/`）、`config/`（L4）
- 技能库：`lsa_C10_skills/`（6 个真实使用过的 Skill）
- 使用证据：`lsa_C10_usage_log.md`、`logs/2026-11-30.md`、`logs/2026-12-01.md`
- 系统复盘：`lsa_C10_AAR.md`；任务过程复盘：`AAR.md`
- AI 过程记录：`lsa_C10_AI日志.md`（11 轮）
- 参考来源：`lsa_C10_拿来说明.md`
- 证据原件：`evidence/`（历史工作日志摘录 + 真实终端回显 + 逐项索引）
- 演示：`lsa_C10_demo.mp4`（18 幕，含真实终端回显与端到端任务）；逐字分镜：`lsa_C10_demo_script.md`

## 快速开始

1. 打开 `AGENT.md`，按其中的「加载顺序」读取身份、工具、相关记忆和相关 Skill。
2. 把新任务写进 `memory/L1_raw/`（按日期新建 Markdown 文件）；本交付包已内嵌一条真实任务样例。
3. 按 `AGENT.md` 的 KSTAR 循环执行：K → S → T → Â → R̂ → A → R → ΔR → 更新记忆。
4. 在 `logs/` 追加当天循环记录，在 `lsa_C10_usage_log.md` 追加真实使用场景。
5. 若同类做法出现第 3 次，按 `lsa_C10_skills/README.md` 的生命周期提炼或迭代 Skill。

## 快速验收

```bash
# 1. 必交文件
for f in lsa_C10_architecture.md lsa_C10_demo.mp4 lsa_C10_skills \
         lsa_C10_usage_log.md lsa_C10_AAR.md lsa_C10_AI日志.md \
         lsa_C10_拿来说明.md AGENT.md AAR.md; do
  test -e "$f" && echo "PASS $f" || echo "FAIL $f"
done

# 2. 卫生检查
grep -R -n -E '____|TODO|待填' . || echo "CLEAN"

# 3. Skill 数量
find lsa_C10_skills -name SKILL.md | wc -l   # 期望 6
```

## 目录结构

```text
C10_lsa/
├── AGENT.md
├── README.md
├── config/
│   ├── identity.md
│   └── tools.md
├── memory/
│   ├── L1_raw/
│   │   ├── 2026-11-30_C10输入.md
│   │   └── 2026-12-01_P0任务输入.md
│   ├── L2_episodes/
│   │   ├── 2026-11-30_KSTAR_C10.md
│   │   └── 2026-12-01_KSTAR_P0.md
│   └── L3_skills/
│       └── README.md（指向 lsa_C10_skills/）
├── lsa_C10_skills/
│   ├── README.md
│   ├── requirement-audit/SKILL.md
│   ├── evidence-based-aar/SKILL.md
│   ├── source-attribution/SKILL.md
│   ├── resilient-publish/SKILL.md
│   ├── long-running-task/SKILL.md
│   └── deployment-check/SKILL.md
├── output/
│   └── 2026-12-01_合规复核输出.md
├── logs/
│   ├── 2026-11-30.md
│   ├── 2026-12-01.md
│   └── 2026-12-01_self_evolution_dry_run.md
├── evidence/
│   ├── INDEX.md
│   ├── SKILL_EVIDENCE.md
│   ├── TIMELINE.md
│   ├── 2026-10-03_C2G_审计原件.md
│   ├── 2026-10-04_C2A_口径原件.md
│   ├── 2026-10-07_C4D_长任务原件.md
│   ├── 2026-11-21_隐藏必交与双口径原件.md
│   ├── 2026-11-29_C6_部署原件.md
│   ├── 2026-11-29_C7_C8_C9_AAR原件.md
│   ├── 2026-11-30_C7_上传原件.md
│   ├── 2026-11-30_C10_终端回显.md
│   └── 2026-12-01_P0_E2E_终端回显.md
├── lsa_C10_architecture.md
├── lsa_C10_usage_log.md
├── lsa_C10_AAR.md
├── lsa_C10_AI日志.md
├── lsa_C10_拿来说明.md
├── AAR.md
├── lsa_C10_demo_script.md
└── lsa_C10_demo.mp4
```

## 必交项对照

| CHALLENGE.md 原要求 | 本包文件 | 状态 |
|---|---|---|
| `姓名_C10_architecture.md` | `lsa_C10_architecture.md` | 已提交 |
| `姓名_C10_demo.mp4` 或录屏 | `lsa_C10_demo.mp4`（18 幕，含真实终端回显与端到端任务）+ `lsa_C10_demo_script.md` | 已提交 |
| `姓名_C10_skills/`（≥5 个真实 Skill） | `lsa_C10_skills/`（6 个，均有使用记录与迭代记录） | 已提交 |
| `姓名_C10_usage_log.md` | `lsa_C10_usage_log.md`（10 个场景） | 已提交 |
| `姓名_C10_AAR.md` | `lsa_C10_AAR.md` | 已提交 |
| `姓名_C10_AI日志.md` | `lsa_C10_AI日志.md`（11 轮） | 已提交 |
| `姓名_C10_拿来说明.md` | `lsa_C10_拿来说明.md`（7 个参考系统） | 已提交 |
| challenge.json / yaml 的 `AGENT.md` | `AGENT.md` | 已提交 |
| 用户额外要求的 `AAR.md` | `AAR.md` | 已提交 |

## 证据链

| 证据 | 作用 |
|---|---|
| `evidence/INDEX.md` | 10 个使用场景 → 原件 → 行号锚点 |
| `evidence/SKILL_EVIDENCE.md` | 6 个 Skill × 至少 1 条可回溯原件 |
| `evidence/TIMELINE.md` | 59 天跨度、9 个活跃日期，明确不主张每日连续 |
| `evidence/2026-12-01_P0_E2E_终端回显.md` | 输入 → Skill → 49 行输出 → L2/日志写回 |
| `logs/2026-12-01_self_evolution_dry_run.md` | 淘汰/组合 dry-run，0 触发，不强行合并 |

## 长期性说明

本系统的使用记录覆盖 2026-10-03 至 2026-12-01，共 59 天，超过挑战检查清单的「至少 2 周」。所有 Skill 的示例都来自既有工作日志中的真实任务，没有为凑数临时编写；`evidence/` 提供历史日志摘录、真实终端回显与逐项索引，便于评审独立回溯。无法代为完成的真实外部动作（例如真实账号群发）已在对应文档中明确标注，不伪装为已完成。

## 已知边界

- **C1 翻译不纳入本次范围：** 没有真实翻译任务日志，不虚构 `translation-skill`；C1–C9 表中已明确标注 scope。
- **Demo 不是 GUI 录屏：** 它是 18 幕自动幻灯片 + 真实终端回显 + 端到端文件操作，不冒充真人操作屏幕。
- **59 天是跨度，不是每日连续：** 9 个活跃日期可回溯；不主张“连续 14 天每天使用”。
- **使用次数是汇总值：** `SKILL_EVIDENCE.md` 证明每个 Skill 至少有一次可回溯执行，不证明每次调用都有独立日志。
- **三个月后是否仍在使用：** 未来事件，当前只有回测计划，没有结果。
