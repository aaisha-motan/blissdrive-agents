# BlissDrive Agents

A comprehensive agent swarm system for BlissDrive digital marketing operations, built for Claude Code / Claude Desktop.

## Overview

This repository contains 15 specialized marketing agents that work together as a coordinated swarm, orchestrated by THE BRAIN (`@bd-swarm-seo-strategist`). Each agent is a domain expert in their field and can be activated via @mention.

## Structure

```
blissdrive-agents/
├── README.md
├── CLAUDE.md                           # Claude Code instructions
│
└── blissdrive-agent-swarm/             # Main skill
    ├── SKILL.md                        # Orchestrator / entry point
    └── references/                     # 15 agent files
        ├── seo-strategist.md           # THE BRAIN - orchestrator
        ├── keyword-research.md         # Keyword discovery & strategy
        ├── onpage-seo.md               # Content optimization
        ├── tech-seo.md                 # Technical SEO
        ├── local-seo.md                # Local SEO & GBP
        ├── link-building.md            # Off-page & citations
        ├── competitor-analysis.md      # Competitive intelligence
        ├── google-ads.md               # PPC / Google Ads
        ├── meta-ads.md                 # Facebook & Instagram Ads
        ├── cro-expert.md               # Conversion optimization
        ├── website-dev.md              # Web development
        ├── ux-design.md                # UX/UI design
        ├── brand-marketing.md          # Brand strategy
        ├── analytics-reporting.md      # Analytics & reporting
        └── social-media.md             # Organic social
```

## The 15 Agents

| Agent | Focus Area |
|-------|------------|
| `@bd-swarm-seo-strategist` | **THE BRAIN** - Strategy & orchestration |
| `@bd-swarm-keyword-research` | Keyword discovery, clustering, prioritization |
| `@bd-swarm-onpage-seo` | Content optimization, E-E-A-T, internal linking |
| `@bd-swarm-tech-seo` | Technical SEO, Core Web Vitals, schema |
| `@bd-swarm-local-seo` | GBP, citations, reviews, local rankings |
| `@bd-swarm-link-building` | Backlinks, outreach, digital PR |
| `@bd-swarm-competitor-analysis` | Competitive intelligence, gap analysis |
| `@bd-swarm-google-ads` | Google Ads / PPC campaigns |
| `@bd-swarm-meta-ads` | Facebook & Instagram advertising |
| `@bd-swarm-cro-expert` | Conversion rate optimization |
| `@bd-swarm-website-dev` | Web development, implementation |
| `@bd-swarm-ux-design` | UX/UI design, conversion design |
| `@bd-swarm-brand-marketing` | Brand strategy, positioning, messaging |
| `@bd-swarm-analytics-reporting` | GA4, GTM, reporting, data analysis |
| `@bd-swarm-social-media` | Organic social media strategy |

## Usage

### In Claude Code / Claude Desktop

1. Reference the skill or agent files in your project
2. Use @mentions to activate specific agents:

```
@bd-swarm-seo-strategist - I need a comprehensive SEO strategy for a local plumber
```

```
@bd-swarm-keyword-research - Find keyword opportunities for basement waterproofing in Chicago
```

```
@bd-swarm-local-seo - Audit the Google Business Profile for this client
```

### Agent Activation

Agents are activated by:
- Direct @mention
- Trigger keywords in conversation
- Handoff from another agent

### Agent Orchestration

`@bd-swarm-seo-strategist` (THE BRAIN) coordinates the entire swarm:

```
User: "New client onboarding for a roofing company"

@bd-swarm-seo-strategist activates in parallel:
├── @bd-swarm-competitor-analysis → Competitive landscape
├── @bd-swarm-keyword-research → Keyword opportunities
├── @bd-swarm-tech-seo → Technical audit
├── @bd-swarm-local-seo → Local presence audit
└── @bd-swarm-analytics-reporting → Tracking setup

Then synthesizes findings into strategy.
```

## Agent Capabilities

Each agent includes:

- **Role Definition** - Expertise and specialization
- **Core Competencies** - What they're experts in
- **Activation Triggers** - When to activate them
- **Inputs Required** - What they need to work
- **Workflow** - Step-by-step process
- **Outputs** - Deliverables they produce
- **Integration Points** - How they work with other agents

## Brand Document Mapping

Agents reference these brand documents:

| Document | Primary Agents |
|----------|----------------|
| Business Utility | @bd-swarm-seo-strategist, @bd-swarm-brand-marketing |
| ICP (Ideal Customer Profile) | @bd-swarm-keyword-research, @bd-swarm-onpage-seo, @bd-swarm-meta-ads |
| Service List | @bd-swarm-keyword-research, @bd-swarm-onpage-seo, @bd-swarm-google-ads |
| Competitor List | @bd-swarm-competitor-analysis, @bd-swarm-link-building |
| Brand Guidelines | @bd-swarm-brand-marketing, @bd-swarm-social-media, @bd-swarm-ux-design |
| Service Area | @bd-swarm-local-seo, @bd-swarm-google-ads |

## Inspired By

This agent swarm architecture is inspired by Chris Labbate's SEOBANK Agents framework.

## License

Internal BlissDrive use only.
