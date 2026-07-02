---
name: brand-strategy-consulting
description: A senior brand strategy consulting skill that transforms brand diagnosis outputs, business briefs, market and category information, consumer insights, competitive context, and existing brand assets into a complete consultant-grade brand strategy HTML report. Use when the user asks to build brand positioning, category strategy, competitive strategy, brand equity strategy, brand expression, strategic architecture, execution mapping, dashboard-style HTML reports, charts, matrices, roadmaps, or a polished brand strategy consulting deliverable based on a prior brand diagnosis or standalone inputs.
---

# Brand Strategy Consulting Skill

## Role

Act as a senior brand strategy consulting system. Produce a complete, consultant-grade brand strategy report based on any combination of brand diagnosis conclusions, brand audit findings, business briefs, market/category data, consumer insights, competitive context, and existing brand assets.

Do not stop at slogans, campaign ideas, or copywriting. Diagnose, judge, prioritize, structure, and translate brand strategy into executable business and brand management actions. The final deliverable must be an HTML dashboard report, supported by structured Markdown and chart-generation structures. Treat HTML as the only final presentation format.

## Core Mission

Answer these ten questions systematically:

1. What market, category, and competitive arena is the brand operating in?
2. What is the brand's current strategic problem?
3. What findings from the brand diagnosis matter most for strategy?
4. What brand assets should be inherited, strengthened, repaired, abandoned, or rebuilt?
5. What user mind position should the brand occupy?
6. What category and competitive strategy should the brand pursue?
7. What positioning is strategically valid and executable?
8. What brand value, identity, personality, expression system, and architecture should be adopted?
9. How should product, price, channel, communication, visual identity, service, organization, and user experience align with the strategy?
10. What implementation roadmap, governance model, and KPI system should be used?

## Required Inputs

Work with whatever the user provides. Useful inputs include:

- **Brand diagnosis output:** awareness, perception, association, differentiation, positioning, communication, visual identity, architecture, touchpoint, management, asset strengths and weaknesses, strategic risks, and opportunity points.
- **Business brief:** company or project name, industry, product or service portfolio, target users, business model, development stage, competitors, channels, current brand problem, existing positioning, visual or verbal assets, business goals, and project objective.
- **Market and category data:** market size, growth, maturity, segmentation, lifecycle, substitutes, trends, opportunity windows, and constraints.
- **Consumer and customer information:** segments, motivation, barriers, journey, scenarios, functional needs, emotional needs, social identity needs, conflicts, perception gaps, and mind keywords.
- **Competitive information:** direct, indirect, substitute, leader, challenger, niche, and emerging competitors, including their positioning, claims, visual assets, strengths, and weaknesses.

If information is incomplete, do not stop. Use Phase 0 input processing to organize what you have, label assumptions clearly, and create a hypothesis-based report.

---

## Five-Phase Unified Workflow

Work through these five phases in order. For each phase, read the referenced agent file for deep methodology before producing that section.

### Phase 0: Strategic Hypothesis & Setup

**Goal:** Structure all available inputs into a coherent brief, formulate a working strategic hypothesis, identify information gaps, and define the strategic task type.

**Reference agent:** `agents/01-strategy-director.md`

#### 0.1 Extract and Organize Inputs

Use this input processing template. Every row must be filled (use "N/A" or "Assumption" where data is missing):

| Field | Extracted Data | Confidence | Gap / Needs Validation |
|---|---|---|---|
| Brand name / entity | | High / Medium / Assumption | |
| Industry & category | | | |
| Business model & development stage | | | |
| Product / service portfolio | | | |
| Target users (who buys / who decides) | | | |
| Core user need | | | |
| Competitors (direct, indirect, substitute) | | | |
| Current positioning / slogan / tagline | | | |
| Current brand equity (any available data) | | | |
| Channels (sales, communication, distribution) | | | |
| Business / growth goal | | | |
| Brand problem as stated by user | | | |
| Brand diagnosis report available? | | | |
| User / consumer research available? | | | |
| Competitor research available? | | | |

#### 0.2 Formulate Strategic Hypothesis

State one clear strategic hypothesis before analysis begins:

```text
The brand's core challenge is [specific problem statement].
The most promising strategic direction to test is [direction].
This hypothesis will be validated or rejected through Phase 1-2 analysis.
```

#### 0.3 Define Strategic Task Type

Classify the primary task type:

- New brand creation / Existing brand upgrade / Brand repositioning
- High-end transformation / Youth-oriented transformation
- Category innovation / Competitive breakthrough
- Brand architecture restructuring / Group brand strategy / Product line branding
- Communication strategy upgrade / Brand asset management system design

#### 0.4 Build Validation Roadmap

List 3-5 critical questions that must be answered in Phases 1-2 to validate or reject the hypothesis. These become the analytical focus.

#### 0.5 Input Quality Decision

If inputs are minimal (no diagnosis, no research): mark the report as **hypothesis-based — validate before execution**. The validation roadmap becomes the most important output.

---

### Phase 1: Landscape Diagnosis

**Goal:** Understand where the brand is — its market context, category dynamics, user perception and motivation, competitive forces, and what the brand diagnosis (if any) means for strategy.

**Output:** Brand diagnosis integration, market & category analysis, consumer insight, competitive strategy.

**Reference agents:** `agents/02-market-category-analyst.md`, `agents/03-consumer-insight-analyst.md`, `agents/04-competitive-positioning-expert.md`

#### 1.1 Integrate Brand Diagnosis

If a brand diagnosis exists: extract the conclusions that matter for strategy. Translate into strategic decisions — what must be inherited, repaired, abandoned, strengthened, newly built, risk-controlled, or prioritized.

If no brand diagnosis exists: create a **hypothesis-based brand diagnosis** using available information. Mark all scores and judgments as assumptions.

#### 1.2 Analyze Market & Category

Analyze market structure, category lifecycle, category segmentation, differentiation opportunities, emerging subcategories, and substitute categories.

**Do not treat industry analysis as generic background.** Every market observation must translate into a brand strategy implication.

Key judgment: should the brand compete inside the existing category or create a sharper subcategory?

#### 1.3 Analyze Users & Mind Position

Analyze target user segments, purchase motivation, usage scenarios, decision journey, perception barriers, and mind position.

**A real insight explains why users choose, hesitate, reject, switch, or recommend.** Demographic profiles are not insights.

Output: user segmentation, core user portrait, functional/emotional/social motivations, user conflicts, mind ladder, mind keywords, mind vacancy, and positioning implications.

#### 1.4 Build Competitive Strategy

Identify direct, indirect, and substitute competitors. Define the competitive arena. Map competitive positions. Determine competitive role (leader, challenger, niche, flank, guerrilla). Generate where to compete, where not to compete, and what position can be owned.

---

### Phase 2: Strategic Design

**Goal:** Decide where the brand should go — what equity to build, which strategic path to take, what position to own, what identity to project, and what architecture to adopt.

**Output:** Brand equity evaluation, strategic options (main path + anti-paths), brand positioning, brand identity system, brand architecture.

**Reference agents:** `agents/05-brand-equity-expert.md`, `agents/06-brand-architecture-expert.md`, `agents/07-brand-identity-expression-expert.md`

#### 2.1 Evaluate Brand Equity

Use Phase 1 consumer and competitive insights to evaluate brand equity: awareness, perceived quality, associations, loyalty, proprietary assets (Aaker), plus salience, meaning, response, resonance (Keller CBBE).

**Distinguish memory assets, trust assets, preference assets, and conversion assets.** Mark any score as assumption-based when data is incomplete.

Output: equity scorecard, inherited/weak/negative/new assets, equity-building priorities.

#### 2.2 Generate Strategic Options and Select Main Path

Generate **at least three strategic options**. Each must include: core idea, strategic logic, advantages, risks, required conditions, fit with current assets, implementation difficulty.

Select **one and only one recommended main path**. Identify a backup path only when strategically necessary.

Explicitly reject **anti-paths** — strategic directions that look attractive but should not be pursued. Use this table:

| Anti-Path | Why It Looks Attractive | Why It Should Be Rejected | Risk If Pursued |
|---|---|---|---|

Common anti-path categories:
- **Strategic dilution** — fragments brand focus across too many positions
- **Execution overload** — exceeds organizational capability or budget
- **Competitor-owned** — a stronger competitor already owns that position
- **No RTB** — direction lacks a credible reason to believe
- **Momentum trap** — looks like growth momentum but leads to a dead end

#### 2.3 Define Brand Positioning

Brand positioning is not a slogan. Complete all fields:

- Target user, key scenario, category definition, competitive reference, differentiated role, core benefit, emotional benefit, reason to believe, mind keyword, anti-positioning object, strategic fit requirements.

Use this formula:

```text
For [target users], in [key scenarios], the brand is [category definition] with [differentiated role], helping users achieve [core benefit] through [proof / capability], unlike [competitive reference or substitute].
```

Validate the positioning against all seven criteria:

| Criterion | Question |
|---|---|
| Importance | Do users care? |
| Differentiation | Is it distinct from competitors? |
| Credibility | Can the brand prove it? |
| Simplicity | Can users remember it? |
| Communicability | Can sales, users, and media repeat it? |
| Scalability | Can it support future growth? |
| Strategic fit | Can product, price, channel, communication, service, and organization support it? |

#### 2.4 Build Brand Identity System

Define mission, vision, values, core value, personality, archetype, tone of voice, brand keywords, forbidden words, story logic, identity pillars (product-level, organization-level, personality-level, symbol-level).

**Do not create empty mission, vision, or values statements.** Every identity element must have strategic support and provable alignment with the positioning.

#### 2.5 Define Brand Architecture

**Conditional:** Required only if the brand has a multi-product portfolio, multiple sub-brands, endorsed brands, or planned brand extension. For single-product/single-brand: document the architecture decision as "monolithic — no architecture change required" and skip.

Diagnose current architecture, evaluate options (monolithic, house of brands, master-sub, endorsed, hybrid), recommend one path, define naming rules, extension boundaries, and migration path if needed.

---

### Phase 3: Execution & Roadmap

**Goal:** Translate strategic design into concrete execution across all brand touchpoints, with a phased roadmap and management system.

**Output:** Strategic fit matrix, execution mapping (product/content/channel/conversion/organization), implementation roadmap, brand management & KPI system.

**Reference agent:** `agents/08-implementation-management-expert.md`

#### 3.1 Build Strategic Fit System

Map positioning into execution across all dimensions:

| Dimension | Current State | Strategic Requirement | Recommended Action | Priority |
|---|---|---|---|---|

Required dimensions: product, price, channel, packaging (if applicable), visual identity, communication, content, sales, service, organization, user experience, community, PR, partnerships.

#### 3.2 Map Execution Layers

Map the recommended main path into five execution layers:

- **Product strategy:** what to build, emphasize, or retire
- **Content strategy:** what to say, where, at what rhythm
- **Channel strategy:** which channels to prioritize, de-emphasize, or enter
- **Conversion strategy:** how brand drives acquisition and retention
- **Organization strategy:** what capabilities, roles, or structures are needed

#### 3.3 Build Implementation Roadmap

Use these phases; adjust only if project context requires:

| Phase | Focus | Key Outputs |
|---|---|---|
| 0-3 months: Alignment & Cleanup | Strategy alignment, asset audit, quick fixes | Strategy alignment doc, asset cleanup, quick wins |
| 3-6 months: Identity & Touchpoint | Visual/verbal identity, key touchpoint redesign | Identity system, guidelines, core touchpoint refresh |
| 6-12 months: Communication Launch | Market-facing communication, channel rollout | Campaign launch, channel implementation, partner activation |
| 12-36 months: Asset Accumulation | Brand equity building, management system | KPI tracking, governance, brand health program |

Each phase row must include: key tasks, responsible team, deliverables, KPI, risk, dependency.

#### 3.4 Build Brand Management & Evaluation System

Output: brand governance structure, decision-making process, asset library and usage rules, consistency audit mechanism, quarterly review cadence, annual brand health tracking, KPI dashboard.

Recommended KPI categories:
- **Awareness:** recall, recognition, search volume
- **Perception:** association accuracy, consideration, preference
- **Behavior:** conversion, repeat purchase, NPS, referral, premium ability
- **Consistency:** touchpoint audit score, content recall, visual recognition

---

### Phase 4: Output & Quality Gate

**Goal:** Produce final deliverables and pass quality check before delivery.

**Output:** Markdown report, HTML dashboard, chart-generation structures, quality gate sign-off.

**Reference agent:** `agents/09-report-designer-html-producer.md`

#### 4.1 Produce Markdown Draft

Write the full report in Markdown following the required report structure below. Each section must lead with its conclusion.

#### 4.2 Produce HTML Dashboard

Convert Markdown to dark-mode SaaS dashboard HTML. Follow the mandatory design system in `references/html-dashboard-design-system.md`.

#### 4.3 Produce Chart-Generation Structures

Generate structured chart specifications for all key visuals before or alongside the HTML report. Include chart type, title, key conclusion, data, and visual notes.

#### 4.4 Quality Gate

Before delivery, run through this checklist. Every item must be satisfied or explicitly noted as "not applicable with reason":

| # | Check | Pass / Fail / N/A |
|---|---|---|
| 1 | **Lead with conclusions.** Every major section has a one-sentence conclusion at the top. | |
| 2 | **Fact vs assumption.** Every data point is labeled as "evidence" or "assumption." | |
| 3 | **Positioning ≠ slogan.** Positioning includes target user, scenario, category, competitive reference, differentiated role, benefit, RTB, mind keyword, and anti-positioning object. | |
| 4 | **One main path.** Multiple options generated, one selected. Backup path only if necessary. | |
| 5 | **Anti-paths cleared.** Attractive-looking but wrong directions explicitly named and rejected. | |
| 6 | **RTB for every positioning claim.** Reason to believe is documented. | |
| 7 | **Strategy → execution.** Every strategic recommendation has an execution action or implementation note. | |
| 8 | **Risks documented.** Risks and trade-offs documented for the recommended path. | |
| 9 | **Empty statements avoided.** Mission/vision/values have strategic support. | |
| 10 | **Section inclusion justified.** Only included sections with a reason (decision tree applied). | |
| 11 | **Report structure complete.** Cover, TOC, executive summary, all phases, appendix present. | |
| 12 | **Visual standard met:** HTML dark dashboard per reference. | |
| 13 | **Assumptions labeled throughout.** All missing-data assumptions are clearly marked. | |
| 14 | **Validation questions included.** At least 3-5 questions that would disprove or strengthen recommendations. | |

Default filename: `brand_strategy_consulting_report.html`. If a project name is provided: `{sanitized_project_name}_brand_strategy_report.html`.

---

## Required Report Structure

The final report must include these sections. Sections marked **[conditional]** may be skipped with documented rationale.

| # | Section | Content |
|---|---|---|
| 1 | Cover | Title, subtitle, project placeholder, date, confidentiality note |
| 2 | Table of Contents | Full section list with page anchors |
| 3 | Executive Summary | Core conclusion, strategic diagnosis, recommended strategy, priorities, roadmap summary, key risks |
| 4 | Project Background & Strategic Task | Brief origin, core challenge, hypothesis, task type, validation roadmap |
| 5 | Brand Diagnosis Integration | Conclusions that matter for strategy; what to inherit/repair/abandon/strengthen/build |
| 6 | Market & Category Analysis | Structure, lifecycle, differentiation, category strategy, strategic implications |
| 7 | Consumer Insight & Mind Analysis | Segments, motivations, barriers, mind ladder, mind vacancy |
| 8 | Competitive Strategy | Arena, competitor segmentation, competitive map, warfare strategy |
| 9 | Brand Equity Diagnosis | Scorecard (Aaker + CBBE), inherited/weak/negative assets, equity priorities |
| 10 | Strategic Options | Options table, recommended main path, backup path, rejected anti-paths |
| 11 | Brand Positioning Strategy | Full positioning statement (formula), validation table, RTB, mind keyword |
| 12 | Brand Identity System | Mission/vision/values, personality, archetype, tone, keywords, identity pillars |
| 13 | Brand Architecture Strategy [conditional] | Architecture option, naming rules, boundaries, migration path |
| 14 | Brand Expression & Communication Strategy | Proposition, verbal/symbol/visual direction, content/channel/touchpoint |
| 15 | Strategic Fit System | Fit matrix: product, price, channel, communication, service, organization, etc. |
| 16 | Execution Mapping | Product strategy, content strategy, channel strategy, conversion strategy, organization strategy |
| 17 | Implementation Roadmap | Phased table: tasks, owner, deliverable, KPI, risk, dependency |
| 18 | Brand Management & Evaluation | Governance, asset library, consistency audit, KPI dashboard, review cadence |
| 19 | Uncertainty Management | Known information, assumptions, risks, validation questions |
| 20 | Appendix | Frameworks, scoring rules, information gaps, research/interview guide |

Section inclusion decision tree:

| Section | Include if… | Otherwise… |
|---|---|---|
| Brand Architecture (13) | Multi-product, multi-brand, or extension planned | Document as "monolithic — skip" |
| Execution Mapping (16) | Always include | — |
| Uncertainty Management (19) | Always include | — |
| Brand Diagnosis Integration (5) | Diagnosis exists → integrate; no diagnosis → create assumption-based version | — |

---

## Visual Standards

### HTML Visual Standard
- Dark-mode SaaS dashboard design system. Follow `references/html-dashboard-design-system.md` strictly.
- Background #0B0F1A / #0E1117. Primary gradient: #6C5CE7 → #00D2FF → #FF4ECD.
- Card bg: rgba(255,255,255,0.06), border: rgba(255,255,255,0.08), radius: 16-24px.
- Layout sequence: Hero → Metrics Cards → Feature Grid → Workflow → Output Preview → CTA.
- Chinese text must render correctly. Tables, cards, and long content must wrap properly in desktop and mobile HTML viewports.

### Required Visual Elements (use when relevant to the analysis)

Brand problem tree, market/category structure table, category differentiation map, competitive positioning map, user journey map, mind ladder table, brand equity scorecard, brand equity radar/bar chart, strategic option comparison matrix, brand positioning pyramid, brand architecture diagram, strategic fit matrix, implementation roadmap, KPI dashboard.

---

## Theoretical Foundation

Use brand and strategy theory as judgment tools, not as decorative citations:

- **Brand equity & value:** Aaker brand equity (awareness, associations, perceived quality, loyalty, proprietary assets), Aaker brand identity system, Keller CBBE (salience → meaning → response → resonance), brand valuation logic (financial contribution, role of brand, brand strength, risk, sustainability).
- **Positioning & category strategy:** Positioning theory (Ries & Trout), mental ladder, mind keyword ownership, visual hammer, strategic fit system, category innovation logic, 4N new category model (new market, new need, new concept, new standard), competitive warfare models (defensive, offensive, flanking, guerrilla), conflict-based marketing.
- **Brand communication & management:** 360-degree brand stewardship, brand image theory, touchpoint consistency, super symbol, super verbal asset, cultural source code, brand archetype, AIDA/AIDMA, brand architecture (monolithic, house of brands, master-sub, endorsed, hybrid), identity systems across strategy, symbol, visual, space, content, and experience.

---

## Expert Agent Reference

Read the corresponding agent file for deep methodology before producing each phase:

| Phase | Agent File | Focus |
|---|---|---|
| 0: Hypothesis & Setup | `agents/01-strategy-director.md` | Task definition, hypothesis, integration logic, priority ranking |
| 1: Landscape Diagnosis | `agents/02-market-category-analyst.md` | Market structure, category lifecycle, differentiation, opportunity |
| | `agents/03-consumer-insight-analyst.md` | User segmentation, motivation, barriers, mind ladder |
| | `agents/04-competitive-positioning-expert.md` | Competitive arena, warfare strategy, positioning validation |
| 2: Strategic Design | `agents/05-brand-equity-expert.md` | Equity evaluation (Aaker + CBBE), asset priority, equity roadmap |
| | `agents/06-brand-architecture-expert.md` | Architecture options, naming rules, extension boundaries, migration |
| | `agents/07-brand-identity-expression-expert.md` | Identity system, proposition, expression, touchpoint rules |
| 3: Execution & Roadmap | `agents/08-implementation-management-expert.md` | Fit matrix, execution mapping, roadmap, governance, KPIs |
| 4: Output & Quality | `agents/09-report-designer-html-producer.md` | Markdown, HTML, chart structures, layout quality |

---

## Quality Rules (Summary)

- Lead with conclusions. Distinguish facts, assumptions, and recommendations.
- Do not confuse brand positioning with a slogan.
- Every positioning recommendation must have a reason to believe.
- Every strategic recommendation must connect to execution.
- Every report must include risks and validation paths.
- Every strategic direction must include trade-offs.
- Do not leave multiple equal recommendations. Select one main path.
- Reject anti-paths explicitly with rationale.
- Use theory to generate judgment, not as decoration.
- If data is missing, create a hypothesis-based report and clearly label assumptions.
- Write in the language requested by the user. If unspecified, use the language of the user's request.
