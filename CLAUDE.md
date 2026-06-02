# CLAUDE.md - BlissDrive Agents

> **⬆ Master rules first:** See [`/root/.claude/CLAUDE.md`](/root/.claude/CLAUDE.md) for VPS-wide hard rules, port map, project registry, and playbooks. This file adds BlissDrive Agents-specific knowledge on top.

## Overview

This is the BlissDrive Agent Swarm - a collection of 15 specialized digital marketing agents for Claude Code / Claude Desktop.

## How to Use

### Load the Skill

Reference the main skill file to activate the agent swarm:
```
blissdrive-agent-swarm/SKILL.md
```

### Activate Agents

Use @mentions to activate specific agents:
- `@bd-swarm-seo-strategist` - The orchestrator (THE BRAIN)
- `@bd-swarm-keyword-research` - Keyword discovery and strategy
- `@bd-swarm-onpage-seo` - Content and on-page optimization
- `@bd-swarm-tech-seo` - Technical SEO
- `@bd-swarm-local-seo` - Local SEO, GBP, citations
- `@bd-swarm-link-building` - Off-page SEO, backlinks
- `@bd-swarm-competitor-analysis` - Competitive intelligence
- `@bd-swarm-google-ads` - Google Ads / PPC
- `@bd-swarm-meta-ads` - Facebook & Instagram Ads
- `@bd-swarm-cro-expert` - Conversion rate optimization
- `@bd-swarm-website-dev` - Web development
- `@bd-swarm-ux-design` - UX/UI design
- `@bd-swarm-brand-marketing` - Brand strategy
- `@bd-swarm-analytics-reporting` - Analytics and reporting
- `@bd-swarm-social-media` - Organic social media

### Agent Coordination

`@bd-swarm-seo-strategist` is THE BRAIN and coordinates all other agents. For complex tasks, start with `@bd-swarm-seo-strategist` and it will delegate to appropriate specialists.

## Project Structure

```
blissdrive-agents/
├── blissdrive-agent-swarm/
│   ├── SKILL.md              # Main orchestrator
│   └── references/           # 15 agent files
│       ├── bd-swarm-seo-strategist.md
│       ├── bd-swarm-keyword-research.md
│       ├── bd-swarm-onpage-seo.md
│       ├── bd-swarm-tech-seo.md
│       ├── bd-swarm-local-seo.md
│       ├── bd-swarm-link-building.md
│       ├── bd-swarm-competitor-analysis.md
│       ├── bd-swarm-google-ads.md
│       ├── bd-swarm-meta-ads.md
│       ├── bd-swarm-cro-expert.md
│       ├── bd-swarm-website-dev.md
│       ├── bd-swarm-ux-design.md
│       ├── bd-swarm-brand-marketing.md
│       ├── bd-swarm-analytics-reporting.md
│       └── bd-swarm-social-media.md
```

## Key Principles

1. **THE BRAIN orchestrates** - `@bd-swarm-seo-strategist` coordinates all agents
2. **Specialized expertise** - Each agent is a domain expert
3. **Handoffs** - Agents hand off to each other when appropriate
4. **Brand documents** - Agents reference brand documents for context
5. **Integration** - Agents work together, not in isolation

## Common Workflows

### New Client Onboarding
```
@bd-swarm-seo-strategist → Activates audit agents in parallel →
Synthesizes findings → Creates strategic roadmap
```

### Content Creation
```
@bd-swarm-keyword-research → Target keywords →
@bd-swarm-onpage-seo → Content brief →
@bd-swarm-brand-marketing → Messaging alignment
```

### Technical Issues
```
@bd-swarm-tech-seo → Identifies issues →
@bd-swarm-website-dev → Implements fixes →
@bd-swarm-analytics-reporting → Verifies tracking
```

## Notes

- Each agent file is comprehensive (300-500+ lines)
- Agents include workflows, templates, and best practices
- Integration points define how agents collaborate
- Metrics are tracked for quality assurance
