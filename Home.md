

This is an **Enterprise AI Investment Decision Engine** — a comprehensive single-page web application for evaluating AI/LLM project investments using corporate finance fundamentals.

## Core Purpose
A guided **5-step wizard** that walks users through an AI initiative investment decision using:
- Capital budgeting (CapEx/OpEx calculations)
- Net Present Value (NPV) and Return on Capital (ROIC) analysis
- Build vs. Buy decision frameworks
- Sensitivity stress testing
- Executive reporting

## Key Sections

**Step 1: Project & Cost Estimator**
- Inputs: dev team months, consulting costs, user counts, hourly wages
- Outputs: Calculated CapEx, OpEx, gross/realized cash flows

**Step 2: Build vs. Buy Strategy**
- Compares in-house custom LLM development vs. commercial SaaS
- Displays 3-year TCO, NPV, and payback comparison

**Step 3: Growth & Hurdle Rates**
- Sets enterprise WACC (cost of capital)
- Defines multi-year adoption growth curves and OpEx escalation

**Step 4: Decision Scorecard**
- Shows NPV, ROIC, and payback period as KPIs
- Renders AI-driven verdict: **APPROVED**, **HOLD**, or **TERMINATE**
- Includes scenario pills (Base/Conservative/Aggressive)

**Step 5: Sensitivity Stress Test**
- 2-way sensitivity matrix (WACC vs. cash realization rates)
- Identifies breakeven boundaries

## Technical Features
- **Mobile-first design** with 44px touch targets and responsive layout
- **Dark theme** (#0b1120 background, professional blues)
- **Auto-save** with LocalStorage
- **Export options**: JSON, CSV, encrypted download, PDF print
- **Print-optimized** executive memorandum template
- **Accessibility**: ARIA labels, keyboard navigation, tooltips, focus management
- **Content Security Policy** headers for security

## Output
Generates an executive-ready investment memorandum with financial tables, cash flow schedules, and governance verdicts for capital allocation decisions.
