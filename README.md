# SugarSaint Course Documentation

**Metabolic Health Course Built with Mintlify**

A comprehensive 12-module course teaching an experimentation-based approach to metabolic health, focusing on PUFA elimination, strategic glucose intake, and body signal awareness.

## 🎯 Project Overview

- **Platform:** Mintlify Documentation
- **Content:** 52,000 words (equivalent to 200-page book)
- **Structure:** 12 modules organized in 3 phases
- **Philosophy:** Body signals > studies, experimentation over dogma
- **GitHub:** [github.com/pwenk/sugarsaint_mintlify_v2](https://github.com/pwenk/sugarsaint_mintlify_v2)

## 📚 Course Structure

### Phase 1: Foundation (Modules 1-3)
- Module 1: Take Stock + Why Everything You Know Is Wrong
- Module 2: The PUFA Problem - The Real Enemy
- Module 3: The Sugar Truth - What They Got Backwards

### Phase 2: Experimentation (Modules 4-7)
- Module 4: Reading Your Body Signals
- Module 5: PUFA Elimination Protocol
- Module 6: The Experiment Library
- Module 7: Thyroid & Hormones

### Phase 3: Refinement (Modules 8-12)
- Module 8: Building Your Personal Protocol
- Module 9: Social Situations & Real Life
- Module 10: Supplements - What Matters, What Doesn't
- Module 11: The Meditative Practice
- Module 12: Long-Term Maintenance - The 90/10 Rule

## 🚀 Quick Start

### Prerequisites
```bash
# Install Mintlify CLI
npm i -g mintlify
```

### Local Development
```bash
# Navigate to project
cd /Users/patrick/documents/vibe/sugarsaint_mintlify_v2

# Start dev server
mintlify dev

# Opens at http://localhost:3000
```

### Deployment
This project auto-deploys via GitHub:

1. Make changes to MDX files or `docs.json`
2. Commit and push to GitHub
3. Mintlify rebuilds automatically (1-2 minutes)
4. Changes appear on live site

```bash
git add .
git commit -m "Description of changes"
git push
```

## 📁 Project Structure

```
sugarsaint_mintlify_v2/
├── docs.json                       # Mintlify config
├── course/
│   ├── overview.mdx               # Course landing page
│   ├── phase1/                    # Foundation modules
│   ├── phase2/                    # Experimentation modules
│   └── phase3/                    # Refinement modules
├── resources/                      # Downloadable PDFs
├── images/                         # Course images
├── logo/                           # Branding assets
├── DESIGN-SYSTEM.md                # Brand design system
├── RESOURCES-TODO.md               # Resource tracking
└── CLAUDE.md                       # AI assistant guidance
```

## 🎨 Brand Design

**Colors:**
- Sacred Gold: `#D4AF37` (primary)
- Pure Cream: `#FFFBF5` (backgrounds)
- Deep Charcoal: `#2C2C2C` (text)
- Honey Amber: `#FFB84D` (accents)

**Typography:** Inter font family

**Design Philosophy:** "Sacred minimalism meets metabolic science"

See `DESIGN-SYSTEM.md` for complete brand guidelines.

## 📝 Content Guidelines

### MDX Frontmatter Format
```mdx
---
title: "Module Title: Subtitle Here"
description: "Brief description"
---
```

**IMPORTANT:**
- Use double quotes in frontmatter (especially with apostrophes/colons)
- No H1 headings in content (Mintlify auto-renders from frontmatter)
- File naming: lowercase with hyphens (e.g., `module3-sugar-truth.mdx`)

### Interactive Components
- `<CardGroup>`, `<Card>` - Layout
- `<Tabs>`, `<Accordion>` - Interactive
- `<Warning>`, `<Info>`, `<Note>` - Callouts
- `<Steps>` - Step-by-step instructions

See [Mintlify Components](https://mintlify.com/docs/content/components)

## 🔧 Common Issues

### Module not appearing in navigation
- Check frontmatter uses double quotes
- Verify path in `docs.json` matches file location
- Ensure no H1 headings in content

### Navigation not updating
- Wait 1-2 minutes after pushing for Mintlify rebuild

## 📖 Documentation

- `CLAUDE.md` - Complete project documentation
- `DESIGN-SYSTEM.md` - Brand design system
- `RESOURCES-TODO.md` - Resource tracking (42 PDFs, 3 spreadsheets)
- `COURSE-BUILD-VALUE.md` - Business model & monetization

## 🔗 Related Projects

- **Marketing Website:** [sugarsaint_website_v2](https://github.com/pwenk/sugarsaint_website_v2)
- Both projects share design system and branding assets

## 📄 License

See `LICENSE` file for details.

## 👤 Author

Patrick Wenk (patrick.k.wenk@gmail.com)

---

**Last Updated:** 2025-10-20
**Status:** Course content complete, resource creation in progress
**Launch:** Q1 2025
