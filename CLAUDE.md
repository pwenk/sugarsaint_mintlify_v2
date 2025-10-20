# CLAUDE.md - SugarSaint Course Documentation (Mintlify)

This file provides guidance to Claude Code when working with the SugarSaint metabolic health course documentation.

## Project Overview

This is a **12-module metabolic health course** built using Mintlify documentation platform. The course teaches an experimentation-based approach to metabolic health, focusing on PUFA elimination, strategic glucose intake, and body signal awareness.

**Course Philosophy:**
- Experimentation over dogma ("test everything, trust your body")
- Body signals as authority (temperature, pulse, energy > studies)
- Practice, not perfection (90/10 rule for sustainability)
- Self-trust over experts (empowering students to be their own authority)

**Total Content:** ~52,000 words (equivalent to 200-page book)

## Project Structure

```
sugarsaint_mintlify_v2/
├── docs.json                       # Mintlify config (with SugarSaint branding)
├── course/
│   ├── overview.mdx               # Course landing page
│   ├── deliverables.mdx           # Course deliverables
│   ├── faq.mdx                    # FAQ page
│   ├── phase1/                    # Foundation (Modules 1-3)
│   │   ├── module1-take-stock.mdx
│   │   ├── module2-pufa-problem.mdx
│   │   └── module3-sugar-truth.mdx
│   ├── phase2/                    # Experimentation (Modules 4-7)
│   │   ├── module4-reading-body.mdx
│   │   ├── module5-pufa-elimination.mdx
│   │   ├── module6-experiment-library.mdx
│   │   └── module7-thyroid-hormones.mdx
│   └── phase3/                    # Refinement (Modules 8-12)
│       ├── module8-personal-protocol.mdx
│       ├── module9-social-situations.mdx
│       ├── module10-supplements.mdx
│       ├── module11-meditative-practice.mdx
│       └── module12-long-term-maintenance.mdx
├── resources/                      # Downloadable PDFs and templates
├── images/                         # Course images and diagrams
├── logo/                           # SugarSaint branding assets
├── DESIGN-SYSTEM.md                # Complete SugarSaint design system
├── RESOURCES-TODO.md               # 42 PDFs + 3 spreadsheets to create
├── RESOURCES-CREATED.md            # Tracking completed resources
├── COURSE-BUILD-VALUE.md           # Value prop & monetization analysis
└── CLAUDE.md                       # This file
```

## Course Structure

### Phase 1: Foundation (Modules 1-3)
- Module 1: Take Stock + Why Everything You Know Is Wrong (30 min, ⭐⭐)
- Module 2: The PUFA Problem - The Real Enemy (45 min, ⭐⭐⭐)
- Module 3: The Sugar Truth - What They Got Backwards (30 min, ⭐⭐)

### Phase 2: Experimentation (Modules 4-7)
- Module 4: Reading Your Body Signals (45 min, ⭐⭐⭐)
- Module 5: PUFA Elimination Protocol (1 hour, ⭐⭐⭐)
- Module 6: The Experiment Library - 20 experiments (1 hour, ⭐⭐⭐)
- Module 7: Thyroid & Hormones - Just Enough Theory (30 min, ⭐)

### Phase 3: Refinement (Modules 8-12)
- Module 8: Building Your Personal Protocol (45 min, ⭐⭐)
- Module 9: Social Situations & Real Life (30 min, ⭐)
- Module 10: Supplements - What Matters, What Doesn't (30 min, ⭐)
- Module 11: The Meditative Practice (30 min, ⭐⭐)
- Module 12: Long-Term Maintenance - The 90/10 Rule (45 min, ⭐⭐⭐)

## Mintlify Platform

### What is Mintlify?

Mintlify is a documentation platform that turns Markdown/MDX files into beautiful, interactive documentation sites.

**Key Features:**
- MDX support (Markdown + React components)
- Built-in navigation and search
- Interactive components (tabs, accordions, cards, etc.)
- Responsive design out of the box
- Git-based deployment (connects to GitHub)

**Official Documentation:** https://mintlify.com/docs

### File Format: MDX with YAML Frontmatter

Every module file uses this structure:

```mdx
---
title: "Module Title: Subtitle Here"
description: "Brief description of what this module covers"
---

**Time to Complete:** 30 minutes

**Priority:** Important ⭐⭐

## What You'll Learn

- Bullet point 1
- Bullet point 2

[Rest of content using Markdown + Mintlify components]
```

**IMPORTANT CONVENTIONS:**
1. **NO H1 headings in content** - Mintlify auto-renders the title from frontmatter
2. **Use double quotes in frontmatter** - Especially for titles with colons, apostrophes, or parentheses
3. **File naming:** Use lowercase with hyphens (e.g., `module3-sugar-truth.mdx`)
4. **Navigation paths:** Match file paths exactly in `docs.json`

### Mintlify Components Used

These special components make the course interactive:

#### Layout Components
```mdx
<CardGroup cols={2}>
  <Card title="Card Title" icon="icon-name">
    Card content here
  </Card>
</CardGroup>
```

#### Interactive Components
```mdx
<Tabs>
  <Tab title="Tab Name">
    Tab content here
  </Tab>
</Tabs>

<AccordionGroup>
  <Accordion title="Question or Section Title">
    Answer or content here
  </Accordion>
</AccordionGroup>

<Steps>
  <Step title="Step 1">
    Step content
  </Step>
</Steps>
```

#### Callout Components
```mdx
<Warning>
  Important warning message
</Warning>

<Info>
  Informational message
</Info>

<Note>
  General note
</Note>
```

**Full Component Documentation:** https://mintlify.com/docs/content/components

### Navigation Configuration (docs.json)

The `docs.json` file controls the entire site structure. It includes:
- SugarSaint brand colors (Sacred Gold #D4AF37)
- Logo configuration
- Navigation tabs and groups
- SEO settings

## Development Workflow

### Local Development

```bash
# Install Mintlify CLI (first time only)
npm i -g mintlify

# Start local dev server
cd /Users/patrick/documents/vibe/sugarsaint_mintlify_v2
mintlify dev

# Opens at http://localhost:3000
```

### Deployment

This project deploys automatically via GitHub:

1. Make changes to MDX files or `docs.json`
2. Commit and push to GitHub
3. Mintlify automatically rebuilds (1-2 minutes)
4. Changes appear on live site

```bash
# Standard git workflow
git add [files]
git commit -m "Description of changes"
git push
```

**GitHub Repository:** `https://github.com/pwenk/sugarsaint_mintlify_v2`
**Git User:** patrick.k.wenk@gmail.com (Patrick Wenk)

## What We've Built

### ✅ Completed

1. **Complete Course Content** (52,000 words)
   - 12 modules organized in 3 phases
   - All modules have proper frontmatter, structure, and interactive components
   - Cross-module linking throughout
   - Learning outcomes, assignments, and deliverables for each module

2. **Navigation Structure**
   - Proper tabs and groups in `docs.json`
   - Sequential module flow with "Continue to Next Module" cards
   - Course overview landing page

3. **Interactive Learning Components**
   - 200+ interactive elements (Cards, Tabs, Accordions, Steps, Warnings, etc.)
   - Before/after comparisons with CodeGroup
   - Collapsible Q&A sections
   - Visual organization with CardGroups

4. **Brand Design System**
   - Complete color palette (Sacred Gold #D4AF37, Pure Cream #FFFBF5, Deep Charcoal #2C2C2C)
   - Typography system (Inter font with full type scale)
   - Mintlify branding applied: Colors (Sacred Gold primary), backgrounds (Pure Cream light), fonts (Inter)

### 🔨 To Be Built

See `RESOURCES-TODO.md` for complete list. Priority order:

**Tier 1 (Critical):**
1. Body Signal Tracking Sheet (30-day printable PDF)
2. PUFA Database (1000+ foods spreadsheet)
3. Experiment Tracker Template (PDF/Spreadsheet)
4. 7-Day PUFA Purge Plan (PDF)
5. Personal Protocol Template (PDF)

**Tier 2 (Important):**
- Safe Foods Shopping List
- Full Experiment Library (20 experiments detailed)
- Restaurant Survival Guide
- All "One-Pager" reference guides

## Common Issues and Solutions

### Module Not Appearing in Navigation

**Symptoms:** Module shows lowercase title, missing colons, or isn't clickable

**Causes:**
- Frontmatter using single quotes with apostrophes/special characters
- Duplicate H1 heading in content
- Path mismatch between `docs.json` and actual file location

**Solutions:**
1. Use double quotes in frontmatter for all titles
2. Never add H1 (`#`) headings in MDX content
3. Verify file path matches exactly in `docs.json`

### Navigation Not Updating

**Cause:** Mintlify needs to rebuild after changes

**Solution:** Wait 1-2 minutes after pushing to GitHub for automatic rebuild

### Components Not Rendering

**Cause:** Incorrect component syntax or capitalization

**Solution:** Check Mintlify docs for exact syntax: https://mintlify.com/docs/content/components

## Design Principles

### Content Structure (Every Module)
1. Time to complete
2. Priority level (⭐ stars)
3. "What You'll Learn" (clear objectives)
4. Core content (digestible sections)
5. "Your Assignment" (actionable tasks)
6. "Learning Outcomes" (completion checkboxes)
7. "The Bottom Line" (key takeaway)
8. "What's Next" (transition to next module)
9. "Deliverables" (downloadable resources)

### Writing Style
- Direct, conversational tone
- No dogma or preaching
- Evidence-based but practical
- Contrarian where warranted (e.g., sugar isn't the enemy)
- Emphasizes self-experimentation over rules

## SugarSaint Brand Design System

**Full Documentation:** See `DESIGN-SYSTEM.md`

**Core Brand Colors:**
- Sacred Gold: `#D4AF37` (primary CTAs, accents)
- Pure Cream: `#FFFBF5` (backgrounds)
- Deep Charcoal: `#2C2C2C` (text, dark sections)
- Honey Amber: `#FFB84D` (secondary accents)

**Typography:** Inter font family
- Headings: Weight 600 (Semi-Bold)
- Body: Weight 400 (Regular)

**Design Philosophy:** "Sacred minimalism meets metabolic science"

## Quick Commands Reference

```bash
# Start local dev server
cd /Users/patrick/documents/vibe/sugarsaint_mintlify_v2
mintlify dev

# Git workflow
git add .
git commit -m "Description"
git push

# Check file paths match navigation
grep -r "course/phase" docs.json
ls -la course/phase*/
```

---

**Last Updated:** 2025-10-20
**Project Status:** Course content complete, design system complete, awaiting resource creation
**Estimated Launch:** 2-3 months with consistent work
