# GitHub AI 产品经理知识生态扫描

> 记录于 2026-08-16。来源：GitHub 公开仓库（HTTPS 克隆）+ 并行研究员深读 + 本人精读。
> 目的：摸底「AI 产品经理」公开知识生态，识别 `pm-mastery` 技能包的结构性缺口，为后续技能升级提供依据（当前状态：仅存证，未改技能包）。

---

## 1. 生态地图

| 仓库 | 星 | 出品 | 定位 | 独有价值 |
|---|---|---|---|---|
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 25k | Paweł Huryn（The Product Compass） | PM Skills 市场：9 插件 68 skill + 42 链式命令 | Strategy Red-Team、Startup Canvas、AI Shipping Kit（意图 vs 实现差距审计） |
| [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | 6.5k | Dean Peters | 旗舰：77 skill + 6 command，三层架构 | 市场情报套件、EOL/生命周期套件、Proof of Life 探针、Autonomous Investigation Protocol（Fact/Inference/Assumption 证据标注） |
| [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) | 1.3k | 个人 | 1098 个技能大合集 | 数量型，深度一般 |
| [RefoundAI/lenny-skills](https://github.com/RefoundAI/lenny-skills) | 1.2k | Refound AI（半官方） | Lenny's Podcast 597 期 + 349 篇 Newsletter → 76 skill | **AI 产品方法论独家**（AI Strategy/Evals/Native-UX）、Measuring PMF、High-Stakes Decisions |
| [SpaceZephyr/pm-skills](https://github.com/SpaceZephyr/pm-skills) | 899 | 中文社区 | 中文 PM 蒸馏工厂：21 skill | **俞军用户价值公式**、专家顾问团评审、build trap 蒸馏 |
| [product-on-purpose/pm-skills](https://github.com/product-on-purpose/pm-skills) | 549 | 组织 | 工程化 PM skill 库：68 skill | Triple Diamond、ToC + Cynefin、多框架交叉对比（分歧即发现） |
| [menkesu/awesome-pm-skills](https://github.com/menkesu/awesome-pm-skills) | 396 | Udi Menkes（Intuit AI PM） | Lenny's Podcast 蒸馏：28 skill | **LNO Framework（Shreyas Doshi）**、7-Mode 能力模型 |
| [amplitude/builder-skills](https://github.com/amplitude/builder-skills) | 143 | Amplitude 官方 | 官方实战验证：7 插件 | Playing to Win、High Output Management、增长诊断、Metric Tree、Growth Loops |
| [fimoklei/pm-ai-playbook](https://github.com/fimoklei/pm-ai-playbook) | 41 | 个人实战 | 意图→代码贯通管线 | CC-SDD 规格驱动开发、PM 五步 workflow 链 |
| [shaan-ad/pm-os](https://github.com/shaan-ad/pm-os) | 30 | 个人 | PM 操作系统：27 skill | Knowledge System（上下文复利）、Decision Record（revisit-if） |

---

## 2. 跨仓库共识（行业共识 = 反复出现）

| 框架 | 出现率 | 我 pm-mastery 是否已覆盖 |
|---|---|---|
| Opportunity Solution Tree（Teresa Torres） | 4/4 | ✅ 已覆盖 |
| Jobs-to-be-Done | 4/4 | ✅ 已覆盖 |
| RICE / ICE / Kano / MoSCoW | 3-4/4 | ✅ 已覆盖 |
| 持续发现 + 假设验证（Torres） | 3/4 | ⚠️ 部分（有 OST，缺持续发现节奏） |
| Cagan outcome-over-output / Empowered vs Feature Team | 3/4 | ❌ 未覆盖 |
| Pre-mortem | 2/4 | ✅ 已覆盖 |
| North Star Metric | 2/4 | ⚠️ 部分（一句带过，无完整方法） |
| Lean Canvas / BMC | 2/4 | ❌ 未覆盖 |

---

## 3. 完整框架清单（按层）

### 3.1 战略层
- **Playing to Win**（Lafley/Martin）— 战略五连问：Winning Aspiration → Where to Play → How to Win → Core Capabilities → Management Systems，配 coherence test + must-be-true 条件反推。出处：amplitude/builder-skills
- **Good Strategy / Bad Strategy**（Rumelt）— 好战略 = Diagnosis + Guiding Policy + Coherent Actions；四大坏战略（Fluff/回避挑战/把目标当战略/坏目标）。✅ 已覆盖
- **7 Powers**（Hamilton Helmer）— 七种护城河 + Present/Strength/Durability 评估。✅ 已覆盖
- **Ansoff Matrix** — 渗透/新市场/新产品/多元化，配证据与风险排序。出处：deanpeters、phuryn
- **Porter's Five Forces** — 五力读行业结构，落到利润池。出处：deanpeters、phuryn
- **SWOT（带证据）** — 收于 S-O/W-T 交叉策略。出处：deanpeters、phuryn
- **PESTEL** — 宏观六维扫描，delta-monitor 做季度增量 diff。出处：deanpeters、phuryn
- **McKinsey Growth Pyramid** — 增长金字塔 L2-L5 四选一。出处：deanpeters
- **TAM / SAM / SOM** — 市场规模三入口测算。出处：deanpeters、phuryn
- **Strategy Red-Team**（phuryn 独有）— 先 steelman 再攻击承重假设，按 impact×likelihood×cheapness-to-test 排序 + kill criteria + 最便宜测试。出处：phuryn/pm-skills

### 3.2 需求发现层
- **The Mom Test**（Rob Fitzpatrick）— 问过去行为非假设、承诺胜过赞美。✅ 已覆盖
- **Opportunity Solution Tree**（Teresa Torres）— outcome→opportunity→solution→experiment 可追溯链。✅ 已覆盖
- **MITRE Problem Framing Canvas** — Look Inward / Outward / Reframe。✅ 已覆盖
- **Lean UX Canvas v2**（Jeff Gothelf）— 围绕「业务问题」而非方案组织。出处：deanpeters
- **Proof of Life（PoL）Probe**（deanpeters 独有）— 5 种一次性廉价验证探针，「侦察而非 MVP，用完即删」。出处：deanpeters
- **Voice of Customer Mining**（deanpeters）— 从公开评论/论坛挖未满足需求。出处：deanpeters

### 3.3 优先级 / 规划层
- **RICE / ICE / Kano / MoSCoW / Cost of Delay / Value-Effort 2×2** — ✅ 已覆盖
- **Theory of Constraints + Cynefin**（product-on-purpose 独有）— ToC 决定「先做哪件事」，Cynefin 决定「计划能有多自信」（Complex 域只做 safe-to-fail 探针）。出处：product-on-purpose/pm-skills
- **LNO Framework**（Shreyas Doshi，menkesu 独有）— Leverage/Neutral/Overhead 三分 + 70/20/10，砍「产品剧场」。出处：menkesu/awesome-pm-skills
- **Three Levels of Product Work**（Shreyas Doshi）— Impact→Execution→Optics，多数团队跳过 Level 1（Why）。出处：menkesu

### 3.4 PRD / 交付层
- **Amazon Working Backwards（PR/FAQ）** — ✅ 已覆盖
- **Mike Cohn User Story + Gherkin** — ✅ 已覆盖（隐式）
- **Richard Lawrence 9 Split Patterns** — ✅ 已覆盖（垂直切片）
- **Jeff Patton User Story Mapping** — ⚠️ 未覆盖（仅有拆分，无故事地图）。出处：deanpeters、SpaceZephyr
- **Epic Hypothesis（if/then）** — 把 epic 写成可验证假设。出处：deanpeters

### 3.5 增长 / 指标层
- **North Star Metrics** — input metrics vs 滞后指标、core action、counter-metrics 质量护栏、NSM 反模式。出处：lenny-skills、amplitude
- **Metric Tree** — 顶层指标分解成带数学关系的树，找真实杠杆点。出处：amplitude/builder-skills
- **Growth Loops** — 识别自增强循环（viral/content/paid/usage），跳线性漏斗。出处：amplitude、lenny-skills
- **诊断式增长**（activation/retention/monetization/acquisition）— 定位 aha moment、time-to-value、留存曲线分解。出处：amplitude/builder-skills
- **Measuring PMF** — Sean Ellis 40% rule、PMF Signal Hierarchy、PMF 是谱系非二元。出处：lenny-skills
- **Pricing Strategy** — 定价模型设计与迭代。出处：lenny-skills

### 3.6 AI 产品层（pm-mastery 完全空白，最稀缺）
- **AI Product Strategy** — wedge（高摩擦场景）→ RAG vs 微调 → graduated autonomy → build for the model's future（Bitter Lesson：别为当下模型短板造脚手架）；护城河 = 垂直化 + 专有数据 + **stickiness over moats**；差异化栈 **Data > Interface > Model**；CC/CD（Continuous Calibration/Development）替代 CI/CD。出处：lenny-skills
- **AI Evals** — human/code/LLM-as-Judge 三种评估、Eval Formula、Eval Improvement Flywheel、RAG 双层评估。出处：lenny-skills
- **AI-Native UX / NLX** — agency-control ladder、fault-tolerant UI、200ms 延迟甜点、empty prompt trap。出处：lenny-skills
- **Building with AI Agents** — Directorial Shift、Junior Intern Test、multi-model peer review。出处：lenny-skills

### 3.7 管理 / 决策层
- **High Output Management**（Andy Grove）— 经理产出=组织产出+邻接组织产出；Leverage（高/低/负）、TRM 任务相关成熟度、决策模型、会议分类。出处：amplitude/builder-skills
- **High-Stakes Decisions** — Eigenquestions、S.P.A.D.E.、RAPID、Type-1/Type-2、SDR。出处：lenny-skills
- **Stakeholder Map（Power×Interest + R/P/D）** — 出处：deanpeters（MITRE ITK）

### 3.8 中文 PM 学派（西方仓库完全缺失）
- **俞军用户价值公式 = 新体验 − 旧体验 − 替换成本** — 替换成本四维：学习/数据迁移/信任/习惯。精准回答「我们更好为什么用户不来」。出处：SpaceZephyr/pm-skills
- **俞军交易模型** — 产品是用户与企业的持续交换，多方可持续才算好交易。出处：SpaceZephyr/pm-skills
- **专家顾问团评审 + 分歧地图** — 评审前预演多方顾虑。出处：SpaceZephyr/pm-skills

### 3.9 基础设施 / 元技能
- **Autonomous Investigation Protocol**（deanpeters 独有）— 问题预算、搜索计划门禁、Fact/Inference/Assumption 三档证据标注、禁编清单、可 diff schema。
- **Knowledge System / 上下文复利**（pm-os）— knowledge/ 目录随使用累积，context compounds。
- **Decision Record（revisit-if）**（pm-os）— 记录备选 + 理由 + 「revisit if」触发条件。
- **CC-SDD 规格驱动开发**（pm-ai-playbook）— intent→discovery→requirements→design→tasks→impl，steering 与 spec 分离 + 人工审批门。

---

## 4. Gap 分析（vs 当前 pm-mastery）

**🔴 结构性缺口（建议优先补）**
1. **AI 产品层**：AI Product Strategy / AI Evals / AI-Native UX —— 「AI 产品经理」最稀缺、传统 PM 方法论完全不覆盖的能力。
2. **战略层**：Playing to Win、Ansoff、Porter、PESTEL、SWOT、TAM/SAM/SOM、McKinsey Growth Pyramid —— 现只有 7 Powers + Rumelt，太薄。
3. **中文 PM 学派**：俞军用户价值公式 / 交易模型 —— 0→1 竞争替代判断的「经济学式」公式，西方框架罕见。

**🟡 增量补充**
4. **增长/指标层**：NSM 完整方法、Metric Tree、Growth Loops、Measuring PMF、Pricing。
5. **管理/决策层**：High Output Management（Grove）、LNO Framework、High-Stakes Decisions、ToC+Cynefin。
6. **优先级补充**：Strategy Red-Team（比 pre-mortem 更锋利）、User Story Mapping、Epic Hypothesis。

**🟢 已覆盖（无需重复）**
OST、JTBD、Mom Test、RICE/ICE/Kano/MoSCoW/Cost of Delay、7 Powers、Rumelt、PR-FAQ、垂直切片拆分、pre-mortem、MITRE Problem Framing Canvas、定位声明。

---

## 5. 建议升级方向（待用户决定，暂未执行）

若后续决定升级 `pm-mastery`，建议分三节并入（每条注明框架名 + 原始仓库 + 记录日期，保持「反教条」原则）：

1. **AI 产品层**（新增整节）：AI Product Strategy + AI Evals + AI-Native UX。
2. **战略层**（扩充）：Playing to Win + Ansoff/Porter/PESTEL/SWOT + TAM/SAM/SOM + McKinsey Pyramid。
3. **增长/管理层**（扩充）：NSM + Growth Loops + Measuring PMF + High Output Management + LNO + High-Stakes Decisions。
4. **中文学派**（可选）：俞军用户价值公式 + 交易模型。

升级时机建议：等真实项目跑过一个完整闭环（PRD→设计/架构→开发→审查→合并）后，结合内部踩坑经验一起校准，避免「只学外部、不接地气」（对应 handoff-protocol §9.3/9.4 的裁剪与外部可信度原则）。

---

## 6. 来源清单

全部通过 HTTPS 公开克隆，访问日期 2026-08-16。星数为访问当日 GitHub API 返回值。

- github.com/phuryn/pm-skills
- github.com/deanpeters/Product-Manager-Skills
- github.com/mohitagw15856/pm-claude-skills
- github.com/RefoundAI/lenny-skills
- github.com/SpaceZephyr/pm-skills
- github.com/product-on-purpose/pm-skills
- github.com/menkesu/awesome-pm-skills
- github.com/amplitude/builder-skills
- github.com/fimoklei/pm-ai-playbook
- github.com/shaan-ad/pm-os
