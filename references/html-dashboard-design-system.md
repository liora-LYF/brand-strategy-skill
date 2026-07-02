# HTML Dashboard Design System

Use this reference whenever the Skill generates an HTML report, report landing page, output preview, or chart dashboard.

## Mandatory Style

- Overall style: dark mode SaaS dashboard.
- Surface style: light glassmorphism.
- Accent style: neon gradient using purple, blue, and pink.
- Layout style: card-based, modular, scannable, and executive-friendly.

## Layout Structure

Use this page order:

```text
Hero Section -> Metrics Cards -> Feature Grid (Skill modules) -> Workflow Section -> Output Preview -> CTA Section
```

### Hero Section

Include report title, one-sentence strategic conclusion, project context, confidence level, and primary CTA.

### Metrics Cards

Use compact cards for strategic metrics such as:

- Strategic clarity score.
- Brand equity score.
- Positioning distinctiveness score.
- Execution readiness score.
- Risk level.
- Validation urgency.

### Feature Grid

Map the ten Skill modules into cards:

1. Input Processing Layer.
2. Brand Diagnosis Layer.
3. Market and User Layer.
4. Competition and Positioning Layer.
5. Brand Asset System.
6. Brand Expression System.
7. Strategic Architecture Layer.
8. Strategic Execution Mapping Layer.
9. Uncertainty Management Layer.
10. Output System Layer.

Each card must use icon + title + description.

### Workflow Section

Show the working sequence from input parsing to Markdown, HTML, and chart generation.

### Output Preview

Preview report sections, charts, scorecards, matrices, roadmap, and KPI dashboard.

### CTA Section

Provide the next action, such as review assumptions, validate research questions, export HTML, or move to implementation planning.

## Color System

```css
:root {
  --bg-primary: #0B0F1A;
  --bg-secondary: #0E1117;
  --gradient-primary: linear-gradient(135deg, #6C5CE7 0%, #00D2FF 52%, #FF4ECD 100%);
  --card-bg: rgba(255,255,255,0.06);
  --card-border: rgba(255,255,255,0.08);
  --text-primary: #F8FAFC;
  --text-secondary: rgba(248,250,252,0.72);
  --text-muted: rgba(248,250,252,0.52);
  --shadow-glow: 0 24px 80px rgba(108,92,231,0.24);
}
```

## Component Rules

- Use rounded cards with 16-24px border radius.
- Use soft shadow and neon glow, not heavy drop shadows.
- Use hover lift effect for interactive cards.
- Use gradient CTA buttons.
- Use icon + title + description for module cards.
- Use consistent spacing and a restrained number of visual effects.
- Keep charts readable against dark backgrounds.
- Tables must use subtle borders and alternating translucent rows.
- Long text must wrap and must not overflow cards.

## CSS Baseline

```css
body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(108,92,231,0.28), transparent 34rem),
    radial-gradient(circle at top right, rgba(255,78,205,0.18), transparent 30rem),
    var(--bg-primary);
  color: var(--text-primary);
  font-family: Inter, "PingFang SC", "Microsoft YaHei", Arial, sans-serif;
}

.dashboard {
  max-width: 1180px;
  margin: 0 auto;
  padding: 48px 24px 72px;
}

.card {
  border: 1px solid var(--card-border);
  background: var(--card-bg);
  border-radius: 20px;
  box-shadow: var(--shadow-glow);
  backdrop-filter: blur(18px);
}

.card:hover {
  transform: translateY(-4px);
}

.gradient-text {
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.cta {
  border: 0;
  border-radius: 999px;
  background: var(--gradient-primary);
  color: white;
  box-shadow: 0 16px 48px rgba(0,210,255,0.22);
}
```

## Chart Generation Structure

For each chart, output data in this structure before rendering:

```json
{
  "chart_id": "brand_equity_scorecard",
  "chart_type": "scorecard | radar | matrix | map | timeline | kpi_dashboard",
  "title": "Chart title",
  "key_conclusion": "One-sentence conclusion",
  "data": [],
  "visual_notes": {
    "theme": "dark-glass-neon",
    "accent_gradient": "#6C5CE7 -> #00D2FF -> #FF4ECD",
    "card_background": "rgba(255,255,255,0.06)"
  }
}
```
