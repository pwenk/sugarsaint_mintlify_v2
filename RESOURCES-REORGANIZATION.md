# Resources Reorganization Plan

## Overview
Simplifying course resources by moving detailed guides to bonus pages and keeping main modules focused on actionable deliverables.

---

## New Bonus Pages Structure

### Module 4 Resources → Bonus Pages
**New Bonus Pages:**
1. **Temperature & Pulse Guide** (`course/bonus/temperature-pulse-guide.mdx`)
   - Reference ranges with interpretations
   - What different temps/pulse rates mean
   - Troubleshooting guide

2. **Pattern Recognition Guide** (`course/bonus/pattern-recognition-guide.mdx`)
   - Common signal patterns and what they indicate
   - Examples: Low temp + low pulse = hypothyroid pattern
   - Interpreting your tracking data

**Main Module Deliverable:**
- Body Signal Tracking Sheet (PDF - remains)

**In-Module Feature:**
- "How Do I Feel?" Assessment → Copy-paste text box with app recommendations

---

### Module 5 Resources → Simplified
**New Bonus Pages:**
1. **Restaurant Order Scripts** (`course/bonus/restaurant-order-scripts.mdx`)
   - Already exists: `restaurant-pufa-detector.mdx` → merge content here

2. **Safe Foods Shopping List** (`course/bonus/safe-foods-shopping.mdx`)
   - Categorized by food types
   - Brand recommendations

**Removed:**
- ~~7-Day PUFA Purge Plan~~ (redundant with module content)
- ~~What's in My Kitchen Audit~~ (already covered in Module 2 bonus)

---

### Module 6 Resources → New Structure
**New Bonus Page:**
1. **Complete Experiment Library** (`course/bonus/experiment-library.mdx`)
   - All 20 experiments organized by difficulty: Easy, Medium, Hard
   - Each experiment includes:
     - What to do
     - Duration
     - What to track
     - Expected effects
     - Troubleshooting
     - FAQ
   - Instructions for creating custom experiments (at bottom)

**Main Module Deliverable:**
- Experiment Tracker Template (remains)

**Removed:**
- ~~Results Analysis Guide~~ (instructions moved into module)
- ~~Custom Experiment Designer~~ (instructions added to experiment library)

---

### Module 7 Resources → Moved
**New Bonus Page:**
1. **Thyroid Support Foods List** (`course/bonus/thyroid-support-foods.mdx`)
   - Foods rich in: Selenium, Iodine, Zinc, Copper, Vitamin A
   - Serving sizes and nutrient amounts
   - Already exists: `thyroid-glucose-connection.mdx` → link to it

**Removed from Module 7, Kept in Module:**
- Thyroid function overview stays in Module 7 content
- No separate deliverable needed

---

### Module 8 Resources → Simplified
**New Bonus Page:**
1. **My Rules & Adjustments** (`course/bonus/my-rules-adjustments.mdx`)
   - Template for writing personal rules
   - When to adjust protocol
   - How to adjust (one variable at a time)
   - Common adjustments for common issues

**Removed:**
- ~~Personal Protocol Template~~ (redundant with module content)
- ~~Results Analyzer~~ (covered in experiment tracker)

---

### Module 9 Resources → Consolidated
**Updated Bonus Pages:**
1. **Restaurant Survival Guide** - merge with existing `restaurant-pufa-detector.mdx`
   - Restaurant type safety ratings
   - Specific order recommendations
   - Scripts for special requests
   - Common chains safe items

2. **Travel Prep Guide** (`course/bonus/travel-prep-guide.mdx`)
   - What to pack (snacks)
   - Finding good restaurants while traveling
   - Hotel room staples

3. **What to Say When People Ask** (`course/bonus/social-scripts.mdx`)
   - Responses for different scenarios
   - Short version, health version, if they push, if genuinely curious

---

### Module 10 Resources → Bonus Page
**New Bonus Page:**
1. **Supplement Cheat Sheet** (`course/bonus/supplement-cheat-sheet.mdx`)
   - The short list (5 supplements worth considering)
   - Dosages and brand recommendations
   - "Do I Need This?" decision tree

---

### Module 11 Resources → Mindset Focus
**New Bonus Page:**
1. **Mindset Shifts & Self-Conception** (`course/bonus/mindset-shifts.mdx`)
   - Changing self-conception before changing everything else
   - "I can lose weight and look great" reframing
   - Journaling prompts for psychological transformation
   - Daily awareness practice (3-question check-in)

**Removed:**
- ~~Meal Meditation Guide~~ (not needed)

---

### Module 12 Resources → Simplified
**New Bonus Page:**
1. **What to Do When Life Happens** (`course/bonus/life-happens-guide.mdx`)
   - How to recover from: Travel, Holidays, Illness, Stress, Injury
   - Step-by-step recovery process

**In-Module:**
- Long-term maintenance written directly in module content
- No separate template needed

**Removed:**
- ~~90-Day Check-in Template~~ (covered in module)

---

## App Recommendations for Module 4 "How Do I Feel?" Assessment

### Recommended Apps (2025)

**Best Overall:**
1. **Daylio** (iOS/Android)
   - One-tap mood tracking
   - Daily reminders
   - Activity tracking
   - Mood/activity pattern charts
   - Free with premium option

2. **How We Feel** (iOS/Android)
   - Created by Pinterest founder + psychologists
   - Completely free (nonprofit)
   - Simple mood logging
   - Guided reflections
   - Breathing exercises

**Great Alternatives:**
3. **Moodflow** (iOS/Android)
   - Free mood and activity tracker
   - Pattern recognition
   - Personal growth challenges

4. **Reflectly** (iOS/Android)
   - AI-powered journaling
   - Daily reflection prompts
   - Mood tracking + context

**For Apple Users:**
5. **Apple Reminders** (Built-in)
   - Simple, no install needed
   - Location-based reminders
   - Can add notes directly

6. **Apple Notes** (Built-in)
   - Quick capture
   - Can set reminders on notes
   - Works across all Apple devices

### Copy-Paste Assessment Template

Users can paste this into any reminder/note app:

```
HOW DO I FEEL? - Daily Check-In

PHYSICAL:
- Energy level (1-10):
- Body temperature (feel warm/cold):
- Digestion (good/bloated/other):
- Sleep quality last night (1-10):

MENTAL:
- Mood (1-10):
- Focus/clarity (1-10):
- Stress level (1-10):

HORMONAL (if applicable):
- PMS symptoms:
- Libido:
- Other:

WHAT I ATE TODAY:
-

NOTES/PATTERNS:
-
```

---

## Updated Bonus Navigation Structure

```json
{
  "group": "Bonus Resources",
  "pages": [
    "course/bonus/restaurant-pufa-detector",
    "course/bonus/kitchen-pufa-audit",
    "course/bonus/thyroid-glucose-connection",
    "course/bonus/good-sugar-vs-bad-sugar",
    "course/bonus/temperature-pulse-guide",
    "course/bonus/pattern-recognition-guide",
    "course/bonus/safe-foods-shopping",
    "course/bonus/restaurant-order-scripts",
    "course/bonus/experiment-library",
    "course/bonus/thyroid-support-foods",
    "course/bonus/my-rules-adjustments",
    "course/bonus/travel-prep-guide",
    "course/bonus/social-scripts",
    "course/bonus/supplement-cheat-sheet",
    "course/bonus/mindset-shifts",
    "course/bonus/life-happens-guide"
  ]
}
```

**Total Bonus Pages:** 16 (4 existing + 12 new)

---

## Summary of Changes

### Resources Eliminated:
- 7-Day PUFA Purge Plan
- What's in My Kitchen Audit (already in bonus)
- Results Analysis Guide
- Custom Experiment Designer
- Personal Protocol Template
- Results Analyzer
- Meal Meditation Guide
- 90-Day Check-in Template

**Total Removed:** 8 resources

### Resources Moved to Bonus:
- Temperature & Pulse Guide
- Pattern Recognition Guide
- Safe Foods Shopping List
- Restaurant Order Scripts
- Complete Experiment Library
- Thyroid Support Foods List
- My Rules & Adjustments
- Travel Prep Guide
- What to Say Scripts
- Supplement Cheat Sheet
- Mindset Shifts guide
- Life Happens Guide

**Total Bonus Pages:** 12 new

### Resources Kept as Main Deliverables:
- Body Signal Tracking Sheet (Module 4)
- Experiment Tracker Template (Module 6)
- PUFA Database (Module 2)
- Module summary one-pagers

**Total Main Deliverables:** ~10 core resources

---

## Implementation Priority

### Phase 1: Create Core Bonus Pages (Week 1)
1. Experiment Library (most complex)
2. Temperature & Pulse Guide
3. Pattern Recognition Guide
4. Safe Foods Shopping List

### Phase 2: Create Support Bonus Pages (Week 2)
5. My Rules & Adjustments
6. Travel Prep Guide
7. Social Scripts
8. Supplement Cheat Sheet

### Phase 3: Create Enhancement Bonus Pages (Week 3)
9. Thyroid Support Foods
10. Mindset Shifts
11. Life Happens Guide
12. Restaurant Order Scripts (merge with existing)

### Phase 4: Update Modules (Week 4)
- Update all modules 4-12 to reference new bonus pages
- Add "How Do I Feel?" copy-paste box to Module 4
- Add app recommendations to Module 4
- Update navigation in docs.json
- Test all links

---

## Benefits of This Reorganization

1. **Simpler module experience** - Less overwhelm, clearer action items
2. **Bonus content adds value** - Premium feel with extensive reference library
3. **Flexible learning** - Students can dive deep or stay light
4. **Better user experience** - Copy-paste features, app integration suggestions
5. **Reduced redundancy** - No duplicate content across modules
6. **Easier maintenance** - Centralized bonus resources
7. **Professional structure** - Core course + extended resources model

---

**Created:** 2025-10-16
**Status:** Plan approved, ready for implementation
