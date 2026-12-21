# Limit Break — sideload test channel

## 2.65.0 (build 265)
- Fixes the onboarding questionnaire where most question labels were invisible: the V5 root now provides the palette text colour (MaterialTheme does not set LocalContentColor, so the transparent Scaffold fell back to black-on-dark). Chip option rows now wrap so no option is clipped.
- Adds a Robolectric render regression test for the questionnaire (first/last/conditional questions, pixel contrast).
- Includes the 2.64 sideload auto-updater (GitHub Releases channel `limitbreak-test-experimental`).

## 2.64.0 (build 264)
- Adds the in-app auto-updater mirroring TankForge.

## 2.63.0 (build 263)
- Ascension Protocol V5 visual redesign.
