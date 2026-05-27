# Claude Code Ads Toolkit

A 28-component system (18 skills + 10 agents) for Claude Code that performs comprehensive paid advertising audits, creative generation, and campaign planning across Google, Meta, LinkedIn, TikTok, Microsoft, YouTube, and Apple Search Ads.

## What It Does

This toolkit turns Claude Code into a full-stack advertising analyst. It can audit live ad accounts, identify wasted spend, generate campaign strategies, extract brand DNA from websites, write ad copy, and generate creative assets — all from the command line.

### Audit Capabilities
- **190+ checks** across 7 ad platforms
- **Weighted scoring system** with per-platform health scores (0-100)
- **Industry-specific benchmarks** for SaaS, e-commerce, B2B, local service, and more
- **Parallel multi-platform audits** with 6 specialised agents running simultaneously
- **Three deliverables**: Audit Report, Action Plan (prioritised), and Quick Wins (< 15 min fixes)

### Creative Pipeline
- **Brand DNA extraction** from any website URL (voice, colours, typography, imagery)
- **Campaign concept generation** with messaging pillars and platform-specific strategies
- **Ad copy writing** with character count validation per platform
- **AI image generation** for platform-sized ad creatives (Gemini, OpenAI, Stability, Replicate)
- **Format validation** with safe zone compliance checking

## Architecture

```
/ads audit
  │
  ├─ Context Intake (industry, budget, platforms)
  │
  ├─ PARALLEL Agent Delegation
  │   ├─ audit-google     (74 checks)
  │   ├─ audit-meta       (46 checks)
  │   ├─ audit-creative   (21 checks across LinkedIn, TikTok, Microsoft)
  │   ├─ audit-tracking   (cross-platform conversion tracking)
  │   ├─ audit-budget     (budget allocation + bidding strategy)
  │   └─ audit-compliance (regulatory + ad policy compliance)
  │
  ├─ Scoring Aggregation
  │   ├─ Per-platform health scores (weighted by category)
  │   └─ Aggregate score (weighted by platform budget share)
  │
  └─ Report Output
      ├─ ADS-AUDIT-REPORT.md
      ├─ ADS-ACTION-PLAN.md
      └─ ADS-QUICK-WINS.md
```

```
/ads dna <url>  →  brand-profile.json
/ads create     →  campaign-brief.md (concepts + copy)
/ads generate   →  ad-assets/ (platform-sized images)
```

## Skill Inventory (18)

### Core Audit Skills
| Skill | Checks | Platforms | Key Focus |
|-------|--------|-----------|-----------|
| `ads` | — | All | Master orchestrator — routes commands, detects industry, delegates |
| `ads-audit` | 190+ | All | Full multi-platform audit with parallel agents |
| `ads-google` | 74 | Google | Conversion tracking, wasted spend, keywords, Quality Score, PMax |
| `ads-meta` | 46 | Meta | Pixel/CAPI, creative fatigue, Advantage+, EMQ scores |
| `ads-linkedin` | 25 | LinkedIn | B2B targeting, Thought Leader Ads, ABM, Lead Gen Forms |
| `ads-tiktok` | 25 | TikTok | Native content, safe zones, Smart+, TikTok Shop |
| `ads-microsoft` | 20 | Microsoft | Google import validation, Copilot integration, CPC advantage |
| `ads-youtube` | — | YouTube | Video ad formats, Shorts, Demand Gen, view-through attribution |
| `ads-apple` | — | Apple | Search Ads, Creative Sets, MMP attribution, TAP coverage |

### Specialised Analysis
| Skill | Purpose |
|-------|---------|
| `ads-creative` | Cross-platform creative quality, fatigue detection, format diversity |
| `ads-landing` | Landing page audit — message match, speed, mobile, trust signals |
| `ads-budget` | Budget allocation (70/20/10 rule), bidding strategy, scaling readiness |
| `ads-competitor` | Competitor ad intelligence, spend estimation, gap analysis |
| `ads-plan` | Strategic ad planning with industry templates and phased rollout |

### Creative Production
| Skill | Purpose |
|-------|---------|
| `ads-dna` | Extract brand identity from URL → `brand-profile.json` |
| `ads-create` | Campaign concepts + copy briefs → `campaign-brief.md` |
| `ads-generate` | AI image generation for ad creatives → `ad-assets/` |
| `ads-photoshoot` | AI product photography in 5 styles (Studio, Floating, Ingredient, In Use, Lifestyle) |

## Agent Inventory (10)

### Audit Agents (6) — Run in parallel
| Agent | Model | Turns | Focus |
|-------|-------|-------|-------|
| `audit-google` | Sonnet | 20 | 74-point Google Ads evaluation |
| `audit-meta` | Sonnet | 20 | 46-point Meta evaluation, EMQ + creative fatigue |
| `audit-creative` | Sonnet | 20 | LinkedIn, TikTok, Microsoft creative (21 checks) |
| `audit-tracking` | Sonnet | 20 | Cross-platform conversion tracking + attribution |
| `audit-budget` | Sonnet | 20 | Budget allocation, bidding, 3x Kill Rule |
| `audit-compliance` | Sonnet | 20 | Ad policies, GDPR/CCPA, Special Ad Categories |

### Creative Agents (4) — Run sequentially
| Agent | Model | Turns | Focus |
|-------|-------|-------|-------|
| `creative-strategist` | Opus | 25 | Campaign concepts, messaging pillars, visual direction |
| `copy-writer` | Sonnet | 20 | Platform-compliant headlines, text, CTAs |
| `visual-designer` | Sonnet | 30 | Image generation prompts, brand injection |
| `format-adapter` | Haiku | 15 | Dimension validation, safe zone compliance |

## Key Decision Frameworks

**3x Kill Rule** — Pause any campaign with CPA > 3x target  
**20% Scaling Rule** — Never increase budget by more than 20% at a time  
**70/20/10 Budget Split** — 70% proven, 20% scaling, 10% testing  
**Creative Fatigue** — Flag when CTR declines > 20% from peak  
**Learning Phase** — Never edit during active learning (resets the phase)

## Reference Files (20)

The `references/` directory contains the knowledge base that powers the audit system:

- **Platform audits**: Detailed checklists for Google (74), Meta (46), LinkedIn (25), TikTok (25), Microsoft (20)
- **Creative specs**: Dimensions, character limits, and safe zones per platform
- **Benchmarks**: Industry-specific CPC, CTR, CVR, ROAS targets
- **Scoring system**: Weighted algorithm for health score calculation
- **Bidding strategies**: Decision trees for bid strategy selection
- **Budget allocation**: Platform selection matrix and frameworks
- **Compliance**: Special Ad Categories, GDPR/CCPA, health advertising policies
- **Brand DNA template**: Schema for brand profile extraction
- **Image providers**: Configuration for Gemini, OpenAI, Stability, Replicate

## Industry Detection

The toolkit automatically detects business type from context and applies appropriate benchmarks:

| Industry | Signals |
|----------|---------|
| SaaS | trial_start events, pricing page targeting, long attribution |
| E-commerce | purchase events, product feeds, Shopping/PMax campaigns |
| Local Service | call extensions, store visits, location targeting |
| B2B Enterprise | LinkedIn active, ABM lists, high CPA tolerance |
| Mobile App | app install campaigns, in-app events, deep linking |
| Real Estate | listing feeds, property-specific landing pages |
| Healthcare | HIPAA flags, health-specific ad policies |
| Finance | Special Ad Categories, financial product compliance |

## Installation

1. Clone into your Claude Code skills directory:
```bash
git clone https://github.com/joelwhittle94/claude-code-ads-toolkit.git
```

2. Copy skills to your Claude Code installation:
```bash
cp -r claude-code-ads-toolkit/skills/* ~/.claude/skills/
cp -r claude-code-ads-toolkit/agents/* ~/.claude/agents/
cp -r claude-code-ads-toolkit/references/* ~/.claude/skills/ads/references/
cp -r claude-code-ads-toolkit/scripts/* ~/.claude/skills/ads/scripts/
```

3. Install Python dependencies (for image generation and landing page analysis):
```bash
pip install -r requirements.txt
```

4. (Optional) Set up image generation:
```bash
export GOOGLE_API_KEY=your-gemini-key  # Default provider
# Or configure alternative providers in references/image-providers.md
```

## Usage

```bash
# Full multi-platform audit
/ads audit

# Single platform deep-dive
/ads google
/ads meta
/ads linkedin

# Brand DNA extraction
/ads dna https://example.com

# Campaign creation pipeline
/ads create        # Generate concepts + copy
/ads generate      # Generate ad images

# Specialised analysis
/ads budget        # Budget allocation review
/ads creative      # Creative fatigue check
/ads landing       # Landing page audit
/ads competitor    # Competitive analysis
/ads plan          # Strategic planning
```

## Licence

MIT
