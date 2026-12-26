# MindPatch — AI-Assisted Digital Detox & Wellness Planner

## Overview

MindPatch is a student-focused wellness planner that promotes mindful technology use, emotional
regulation, and healthier daily habits. It combines mood logging, screen-time awareness, an
AI-simulated detox planner, gratitude journaling, and gamified habit tracking in one calm,
non-judgmental app.

## Problem

Students report digital fatigue, academic burnout, and screen-time-induced stress. Willpower
alone fails because scrolling products are engineered as habit loops. MindPatch intervenes
gently inside the same loop.

## Key Features (all 5 compulsory)

1. **Mood Logging** — emoji slider + color-coded entries, done in ≤ 2 taps.
2. **Screen-Time Dashboard** — manual input/sync, 7-day view, personal goals (no comparisons).
3. **AI Detox Planner** — rule-based suggestions from mood, usage and time-of-day; adapts after 5 days.
4. **Gratitude Journal** — prompt-led, under 60 seconds, resurfaces past positives on low-mood days.
5. **Habit Tracker + Rewards** — streaks that pause (never reset), badges, Mind Garden growth metaphor.

## App Flow

Home (today's plan) → Mood Logger → Dashboard → AI Planner → Journal → Track & Garden.
Bottom tab navigation; every screen ≤ 2 taps apart.

## AI Logic

Rule engine (see [docs/ai-logic.md](docs/ai-logic.md) and the flowchart there):
`IF mood < 3 AND screen time > 2 hrs → suggest a 20-min break.`
A behavior log (Google Sheets model) simulates 5-day adaptation of timing, activity type and tone.
Future: sentiment analysis, wearables, calendar sync.

## Research Basis

- WHO-EURO-2025 guidance on social media & adolescent mental health.
- Digital mindfulness meta-analyses (PMC8221420, PMC9638701).
- Behavior-change frameworks: Fogg Behavior Model, habit loops (Eyal), nudge theory (Thaler & Sunstein), Octalysis core drives.
- Competitive study: Headspace, Forest, Reflectly (details in [docs/research.md](docs/research.md)).

## Prototype & Screenshots

- Figma: https://www.figma.com/make/j8sXCkMkGHLAcNaMTUtBMb/Scenario-2-Prototype?p=f&t=GvtBI7Jzob60AXO6-0&fullscreen=1
- Screenshots in [/screenshots](/screenshots) (Home, Mood, Dashboard, Planner, Journal, Track, Tips)
