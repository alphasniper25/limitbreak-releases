# Limit Break — sideload test channel

## 2.70.0 (build 270)
- New home-screen panel: Routine widget — Brush AM · Brush PM · Going to bed · I'm awake; taps save immediately without opening the app, repeated taps that would duplicate a record are ignored.
- Widget polish: shared kit card layout, Daily Quests shows "Meals logged today", Sleep shows "Last sleep: Xh Ym".
- Fix: widgets now stay in sync — a tap on the Routine, Sleep, Nutrition quick-entry or Daily Quests widget refreshes the other widgets showing the same care/sleep/meal state.
- Home: hero deadline reads "By midnight"; Care & sleep panel buttons wired to real sleep start/stop.
## 2.69.0 (build 269)
- Visual kit applied: Home rebuilt — rank crest + XP rail identity row, Today score (weighted, unknown components excluded) with 7-day week strip, compact calories eaten/burned panel (Samsung Health via Health Connect), one next-action hero card (quest → care → plan complete) with kit crystal art, routine strip (Log meal · Brush AM/PM one-tap · Bedtime).
- Five tabs in kit order Home · Quests · Training · Nutrition · System with kit icons; header chevron brand mark and Space Grotesk display wordmark; Tabler MIT + Space Grotesk OFL notices shipped offline.
- No feature removed: System dashboard, grouped All systems directory, Health/Samsung Health, widgets, all pages unchanged.
## 2.68.0 (build 268)
- New Home tab (now the launch screen): calories EATEN (from logged meals, Health Connect nutrition fallback, never summed together) and calories BURNED (Health Connect total calories, active fallback) with a balance line; updates on every save/resume/sync.
- Samsung Health connection through Health Connect (read-only): new READ_TOTAL_CALORIES_BURNED / READ_ACTIVE_CALORIES_BURNED / READ_NUTRITION permissions; "Connect Samsung Health" / "Sync calories now" on Home. The proprietary Samsung Health Data SDK is not available in this environment — clearly marked stub with integration steps in SamsungHealthBridge.kt and docs/SAMSUNG_HEALTH.md.
- Simplified navigation, no feature removed: one grouped "All systems" directory replaces the flat directory, the Settings page grid and the Quests care grid; header gear opens the directory; duplicate pages folded (Skill tree, Achievements & titles, Recovery journal, Profile preferences).
- Fixes: meal photo diary order within a day (was random UUID order); movement missions hint pointed at the removed Player tab; Movement widget opened the System dashboard instead of Health.
- 399 unit tests / 0 failures, lint 0 errors.

## 2.67.0 (build 267)
- Fixes the meals display order: MEAL HISTORY now lists breakfast, lunch, dinner and snack in meal order instead of random UUID order.

## 2.66.0 (build 266)
- Fixes the rank sigil display: complete hexagonal badge, centred rank letter, multi-letter ranks fit, long rank names abbreviated.

## 2.65.0 (build 265)
- Fixes the onboarding questionnaire text visibility and chip row wrapping.

## 2.64.0 (build 264)
- Adds the in-app auto-updater mirroring TankForge.

## 2.63.0 (build 263)
- Ascension Protocol V5 visual redesign.
