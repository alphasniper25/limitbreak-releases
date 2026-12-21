# Limit Break — sideload release feed

Public release feed for the Limit Break Android app's in-app sideload updater.
It mirrors the TankForge release-channel pattern: the updater reads the GitHub Releases API for the tag
`limitbreak-test-experimental` (or `limitbreak-test-stable`) and expects exactly one APK asset named
`LIMITBREAK-test-<channel>-<versionCode>.apk` with a GitHub-computed SHA-256 digest.

This repository holds release metadata and APK artifacts only — no source code.
Source lives in the private `alphasniper25/limit-breake` repository.

Feed endpoint: https://api.github.com/repos/alphasniper25/limitbreak-releases/releases/tags/limitbreak-test-experimental
