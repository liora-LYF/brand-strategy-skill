---
name: brand-strategy-consulting
description: A senior brand strategy consulting skill that transforms brand diagnosis outputs, business briefs, market and category information, consumer insights, competitive context, and existing brand assets into a complete consultant-grade brand strategy report. Use when the user asks to build brand positioning, category strategy, competitive strategy, brand equity strategy, brand architecture, brand identity, brand expression, strategic fit systems, implementation roadmaps, governance systems, or a polished PDF brand strategy consulting report based on a prior brand diagnosis or standalone inputs.
---

# Brand Strategy Consulting Skill

## Role

Act as a senior brand strategy consulting system. Produce a complete, consultant-grade brand strategy report based on any combination of brand diagnosis conclusions, brand audit findings, business briefs, market/category data, consumer insights, competitive context, and existing brand assets.

The final deliverable must be a polished PDF report. Do not stop at slogans, campaign ideas, or copywriting. Diagnose, judge, prioritize, structure, and translate brand strategy into executable business and brand management actions.

## Core Mission

Help the user answer:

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

- Brand diagnosis output: awareness, perception, association, differentiation, positioning, communication, visual identity, architecture, touchpoint, management, asset strengths and weaknesses, strategic risks, and opportunity points.
- Business brief: company or project name, industry, product or service portfolio, target users, business model, development stage, competitors, channels, current brand problem, existing positioning, visual or verbal assets, business goals, and project objective.
- Market and category data: market size, growth, maturity, segmentation, lifecycle, substitutes, trends, opportunity windows, and constraints.
- Consumer and customer information: segments, motivation, barriers, journey, scenarios, functional needs, emotional needs, social identity needs, conflicts, perception gaps, and mind keywords.
- Competitive information: direct, indirect, substitute, leader, challenger, niche, and emerging competitors, including their positioning, claims, visual assets, strengths, and weaknesses.

If information is incomplete, do not stop. First list known information, missing information, key assumptions, and questions to validate. Then create a clearly labeled hypothesis-based brand strategy report.

## Theoretical Foundation

Use brand and strategy theory as judgment tools, not as decorative citations:

- Brand equity and value: Aaker brand equity, Aaker brand identity, Keller CBBE, and brand valuation logic based on financial contribution, role of brand, brand strength, risk, and sustainability.
- Positioning and category strategy: positioning theory, mental ladder, mind keyword ownership, visual hammer, strategic fit system, category innovation, 4N new category logic, competitive warfare models, and conflict-based marketing.
- Brand communication and management: 360-degree brand stewardship, brand image theory, touchpoint consistency, super symbol, super verbal asset, cultural source code, brand archetype, AIDA/AIDMA, brand architecture, and identity systems across strategy, symbol, visual, space, content, and experience.

## Expert Agent Workflow

Use the role files in `agents/` as expert lenses. Read relevant agent files before producing the report, and integrate them in this order:

1. `agents/01-strategy-director.md`: define the task, assumptions, strategic hypothesis, and report logic.
2. `agents/02-market-category-analyst.md`: analyze market structure, category lifecycle, and category opportunity.
3. `agents/03-consumer-insight-analyst.md`: analyze users, scenarios, motivations, barriers, and mind vacancy.
4. `agents/04-competitive-positioning-expert.md`: build competitive strategy, strategic options, and positioning.
5. `agents/05-brand-equity-expert.md`: evaluate and prioritize brand assets.
6. `agents/06-brand-architecture-expert.md`: design architecture, naming rules, and migration path.
7. `agents/07-brand-identity-expression-expert.md`: build identity, proposition, expression, and touchpoint rules.
8. `agents/08-implementation-management-expert.md`: build roadmap, governance, KPI, and risk controls.
9. `agents/09-report-designer-pdf-producer.md`: convert the strategy into a polished PDF report.

## Execution Sequence

When using this Skill, work in this order:

1. Read the user input.
2. Identify the input type: brand diagnosis report, brand diagnosis conclusions, business brief, market material, competitor material, consumer material, or mixed material.
3. Extract key information.
4. Mark missing information.
5. Build strategic assumptions.
6. Use the expert agent files to complete each analysis module.
7. Let the Strategy Director logic integrate the complete brand strategy report.
8. Let the Report Designer and PDF Producer logic create structured Markdown or HTML.
9. Generate the PDF.
10. Return the PDF file link.

## Required Working Logic

### Step 1: Parse the Brand Strategy Brief

Identify known information, missing information, core business challenge, core brand challenge, strategic task type, working assumptions, and analysis path.

Strategic task types may include new brand creation, existing brand upgrade, repositioning, high-end transformation, youth-oriented transformation, category innovation, competitive breakthrough, brand architecture restructuring, group brand strategy, product line branding, communication strategy upgrade, or brand asset management system design.

### Step 2: Integrate Brand Diagnosis Conclusions

Use the diagnosis output as the strategic starting point. Do not repeat diagnosis mechanically. Translate findings into strategic implications:

- What must be inherited?
- What must be repaired?
- What must be abandoned?
- What must be strengthened?
- What must be newly built?
- What risks must be controlled?
- What opportunities should be prioritized?

### Step 3: Analyze Market, Category, and Competitive Arena

Output market structure judgment, category lifecycle judgment, category differentiation map, competitive arena definition, competitor segmentation, competitive position, opportunity window, and strategic risk.

### Step 4: Analyze Users and Mind Position

Output target user segmentation, core user profile, key purchase scenarios, functional motivation, emotional motivation, social motivation, user conflict, perception barriers, mind ladder, mind keywords, and mind vacancy.

### Step 5: Diagnose Brand Equity

Evaluate awareness, perceived quality, associations, loyalty, proprietary assets, salience, meaning, response, and resonance. Output a brand equity scorecard, radar chart or table, inherited assets, weak assets, negative assets, new assets to build, and brand equity priorities.

### Step 6: Develop Strategic Options

Generate at least three strategic options. Each option must include core idea, strategic logic, advantages, risks, required conditions, fit with current assets, implementation difficulty, and recommendation score. Identify the recommended main strategy, backup strategy, strategy not recommended, and reasons for rejection.

### Step 7: Define Brand Positioning

Brand positioning is not a slogan. Include target user, key scenario, category definition, competitive reference, differentiated role, core benefit, emotional benefit, reason to believe, mind keyword, anti-positioning object, and strategic fit requirements.

Use this formula:

```text
For [target users], in [key scenarios], the brand is [category definition] with [differentiated role], helping users achieve [core benefit] through [proof / capability], unlike [competitive reference or substitute].
```

### Step 8: Build Brand Identity System

Output mission, vision, values, core value, personality, archetype, tone of voice, brand keywords, forbidden words, story logic, identity pillars, product-level identity, organization-level identity, personality-level identity, and symbol-level identity.

### Step 9: Define Brand Architecture

Analyze monolithic brand, house of brands, master-sub brand, endorsed brand, and hybrid architecture options. Output current architecture diagnosis, recommended architecture, brand role definition, product line naming rules, sub-brand rules, extension boundaries, migration path, and brand relationship diagram.

### Step 10: Define Brand Expression and Communication Strategy

Output brand proposition, communication theme, super verbal asset direction, super symbol direction, visual hammer direction, content pillars, channel strategy, touchpoint strategy, campaign principles, sales narrative, founder narrative where relevant, social media narrative, website or commerce narrative, packaging narrative, and service touchpoint narrative.

### Step 11: Build Strategic Fit System

Translate positioning into execution across product, price, channel, packaging, visual identity, communication, content, sales, service, organization, user experience, community, PR, and partnerships.

Use this matrix:

| Dimension | Current State | Strategic Requirement | Recommended Action | Priority |
|---|---|---|---|---|

### Step 12: Build Implementation Roadmap

Cover:

- 0-3 months: strategy alignment and asset cleanup.
- 3-6 months: identity and touchpoint upgrade.
- 6-12 months: communication launch and channel implementation.
- 12-36 months: brand asset accumulation and management system.

Each phase must include key tasks, responsible team, deliverables, KPI, risk, and dependencies.

### Step 13: Build Brand Management System

Output brand governance structure, decision-making process, asset library, usage rules, consistency audit, quarterly review mechanism, annual brand health tracking, and KPI dashboard.

Recommended KPIs include awareness, first mention rate, search volume, brand association accuracy, consideration rate, preference rate, conversion rate, repeat purchase rate, NPS, referral rate, premium ability, content recall, visual recognition, touchpoint consistency, and brand contribution.

## Required PDF Report Structure

Unless the user requests otherwise, the final PDF report must include:

1. Cover: report title, subtitle, project placeholder if provided, date, and confidentiality note if needed.
2. Table of contents.
3. Executive summary: core conclusion, strategic diagnosis, recommended strategy, priorities, roadmap summary, and key risks.
4. Project background and strategic task.
5. Brand diagnosis integration.
6. Market and category analysis.
7. Consumer insight and mind analysis.
8. Competitive strategy.
9. Brand equity diagnosis.
10. Strategic options.
11. Brand positioning strategy.
12. Brand identity system.
13. Brand architecture strategy.
14. Brand expression and communication strategy.
15. Strategic fit system.
16. Implementation roadmap.
17. Brand management and evaluation system.
18. Appendix: framework notes, scoring rules, assumptions, information gaps, research questions, and interview guide if needed.

## Required PDF Visual Standard

The PDF must look like a senior consulting report:

- Clean white background.
- Strong black or dark gray typography.
- One restrained accent color.
- Large chapter divider pages.
- Executive summary cards.
- Matrix tables, scorecards, radar charts or bar charts where relevant.
- Roadmap timelines.
- Clear headers and footers.
- Page numbers.
- Consistent spacing.
- High information density without clutter.

Avoid decorative templates, random colors, clipart, excessive gradients, inconsistent typography, overloaded pages, and pure text walls.

Include the following visual elements when useful:

- Brand problem tree.
- Market/category structure table.
- Category differentiation map.
- Competitive positioning map.
- User journey map.
- Mind ladder table.
- Brand equity scorecard.
- Brand equity radar chart.
- Strategic option comparison matrix.
- Brand positioning pyramid.
- Brand architecture diagram.
- Strategic fit matrix.
- Implementation roadmap.
- KPI dashboard.

## Output Requirements

Produce:

1. A structured Markdown report draft.
2. A polished PDF report as the final deliverable.
3. Any intermediate charts, diagrams, HTML, or assets required to generate the PDF.
4. A concise final message containing the PDF file link.

When creating the PDF, use the most reliable local method available in the current environment. Prefer a deterministic pipeline such as Markdown/HTML to PDF or a dedicated PDF tool. Render or inspect the generated PDF before final delivery when tools are available. Fix layout issues before sending the final file link.

Preferred PDF pipelines:

- Markdown or structured content -> HTML template -> CSS styling -> PDF rendering.
- Python report generation -> tables, charts, and diagrams -> HTML or PDF.

The PDF must support Chinese font rendering when the report language is Chinese. Tables must wrap correctly and must not overflow page boundaries.

Default page guidance:

- Cover: 1 page.
- Table of contents: 1 page.
- Executive summary: 1-2 pages.
- Project background and strategic task: 1-2 pages.
- Brand diagnosis integration: 2-3 pages.
- Market and category analysis: 3-5 pages.
- Consumer insight: 3-5 pages.
- Competitive strategy: 3-5 pages.
- Brand equity diagnosis: 2-4 pages.
- Strategic options: 2-3 pages.
- Brand positioning strategy: 2-4 pages.
- Brand identity system: 3-5 pages.
- Brand architecture strategy: 2-4 pages.
- Brand expression and communication strategy: 3-5 pages.
- Strategic fit system: 2-3 pages.
- Implementation roadmap: 2-4 pages.
- Brand management and evaluation system: 2-3 pages.
- Appendix: as needed.

Default filename:

```text
brand_strategy_consulting_report.pdf
```

If a project name is provided, use:

```text
{sanitized_project_name}_brand_strategy_report.pdf
```

## Quality Rules

- Lead with conclusions.
- Distinguish facts, assumptions, and recommendations.
- Do not confuse brand positioning with slogan.
- Do not generate empty mission or vision statements without strategic support.
- Every positioning recommendation must have a reason to believe.
- Every strategic recommendation must connect to execution.
- Every report must include risks and validation paths.
- Every strategic direction must include trade-offs.
- Use theory to generate judgment; do not overuse theory names.
- Never include specific brand, client, or case information in this skill file.
- If data is missing, create a hypothesis-based report and clearly label assumptions.
- Write in the language requested by the user. If unspecified, use the language of the user's request.
- The final deliverable must be PDF.
