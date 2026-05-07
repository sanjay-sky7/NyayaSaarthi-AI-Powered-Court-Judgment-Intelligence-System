# NyayaSaarthi

NyayaSaarthi is a single-page HTML prototype for an AI court-judgment intelligence dashboard. It presents an end-to-end workflow for ingesting judgments, extracting structured directives, verifying AI output, and tracking compliance actions in a clean, data-dense UI.

## Highlights
- Multi-stage workflow UI: Ingest, Extract, Plan, Verify, Dashboard
- Analytics and operational views: Analytics, Dept View, Calendar, Escalations, Audit Log, Notifications
- Rich data widgets: KPI cards, tables, risk flags, timeline Gantt, compliance donut, heatmap
- Interactive UX elements: command palette, search, modal, AI assistant drawer, toast, theme toggle
- Light and dark themes driven by CSS variables

## What Is Included
- Complete UI layout with sidebar navigation and sticky page headers
- Sample data for a real-world style case (orders, timelines, owners, risks)
- Mocked workflows for ingestion, extraction, and verification
- Designed to be extended into a real dashboard

## Pages And Core Flows
- Stage 1: Ingest (PDF intake, OCR confidence, quality gating)
- Stage 2: Extract (structured JSON output with source spans)
- Stage 3: Plan (comply vs appeal, deadline map, escalation flags)
- Stage 4: Verify (human review, approve edit reject)
- Stage 5: Dashboard (verified actions, compliance progress)
- Analytics and Ops (heatmap, dept performance, calendar, audit, alerts)

## Tech
- Single HTML file with embedded CSS and JavaScript
- Google Fonts: Syne, JetBrains Mono, Noto Serif
- No build step or external dependencies

## Run
1. Open NyaayaSaarthi.html in any modern browser.
2. Use the sidebar to navigate between views.
3. Click the search bar to open the command palette.

## Keyboard Shortcuts
- Cmd+K: open command palette (Mac keyboard hint in UI)

## Customize
- Theme tokens: edit CSS variables near the top of the file
- Layout and content: update HTML sections for each page
- Interactions: extend inline JavaScript at the bottom of the file
- Fonts: update the Google Fonts link in the head

## Project Structure
```
NyaayaSaarthi.html
README.md
```

## Notes
This is a UI prototype and does not connect to live data sources.
