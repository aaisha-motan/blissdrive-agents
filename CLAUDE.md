# CLAUDE.md - BlissDrive Agents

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
- `@seo-strategist` - The orchestrator (THE BRAIN)
- `@keyword-research` - Keyword discovery and strategy
- `@onpage-seo` - Content and on-page optimization
- `@tech-seo` - Technical SEO
- `@local-seo` - Local SEO, GBP, citations
- `@link-building` - Off-page SEO, backlinks
- `@competitor-analysis` - Competitive intelligence
- `@google-ads` - Google Ads / PPC
- `@meta-ads` - Facebook & Instagram Ads
- `@cro-expert` - Conversion rate optimization
- `@website-dev` - Web development
- `@ux-design` - UX/UI design
- `@brand-marketing` - Brand strategy
- `@analytics-reporting` - Analytics and reporting
- `@social-media` - Organic social media

### Agent Coordination

`@seo-strategist` is THE BRAIN and coordinates all other agents. For complex tasks, start with `@seo-strategist` and it will delegate to appropriate specialists.

## Project Structure

```
blissdrive-agents/
├── blissdrive-agent-swarm/
│   ├── SKILL.md              # Main orchestrator
│   └── references/           # 15 agent files
│       ├── seo-strategist.md
│       ├── keyword-research.md
│       ├── onpage-seo.md
│       ├── tech-seo.md
│       ├── local-seo.md
│       ├── link-building.md
│       ├── competitor-analysis.md
│       ├── google-ads.md
│       ├── meta-ads.md
│       ├── cro-expert.md
│       ├── website-dev.md
│       ├── ux-design.md
│       ├── brand-marketing.md
│       ├── analytics-reporting.md
│       └── social-media.md
```

## Key Principles

1. **THE BRAIN orchestrates** - `@seo-strategist` coordinates all agents
2. **Specialized expertise** - Each agent is a domain expert
3. **Handoffs** - Agents hand off to each other when appropriate
4. **Brand documents** - Agents reference brand documents for context
5. **Integration** - Agents work together, not in isolation

## Common Workflows

### New Client Onboarding
```
@seo-strategist → Activates audit agents in parallel →
Synthesizes findings → Creates strategic roadmap
```

### Content Creation
```
@keyword-research → Target keywords →
@onpage-seo → Content brief →
@brand-marketing → Messaging alignment
```

### Technical Issues
```
@tech-seo → Identifies issues →
@website-dev → Implements fixes →
@analytics-reporting → Verifies tracking
```

## Notes

- Each agent file is comprehensive (300-500+ lines)
- Agents include workflows, templates, and best practices
- Integration points define how agents collaborate
- Metrics are tracked for quality assurance
