# Cloud Cannon — mandatory pre-publishing checklist

**Release blocker: do not submit to CrazyGames, YouTube Playables, app stores, or public production distribution until the following is complete.**

## Remove every development/testing shortcut

- [ ] Remove the developer-level menu (`#devJump`), level-jump input, keep-score checkbox, bonus test button, Level 17 boss selector and every boss test/reset shortcut.
- [ ] Remove the Level 16 rare-cloud forced test spawn, one-hit rare-cloud behavior, automatic preview loops and `?test=`, `?farm=`, `?boss=`, `?rainbowPreview=` URL overrides. Rare clouds should appear only through the approved progression/spawn rules.
- [ ] Restore Level 17 to its intended standard level progression. Keep approved boss assets, natural boss schedule (9, 19, 29, …), and boss mechanics only; remove the special lab crop goal, initial crop grants, and test save namespace.
- [ ] Set `TEST_BOOSTERS` to false and remove the override itself, free test boosters/flare, feature unlock bypasses and other testing grants. Preserve normal earned booster unlocks and purchasing rules.
- [ ] Remove all admin/developer controls and exposed tuning parameters (including any admin settings in the Settings pane); retain only genuine player-facing settings, such as sound/music controls and accessibility.
- [ ] Remove tester-only labels, debug text, CSS, hotkeys, preview paths, and any test-only save reset behavior. Confirm all test URLs are ignored on the release build.
- [ ] Confirm new players start at Level 1, existing legitimate saves migrate appropriately, progression and costs are correct, and normal boss levels require both boss defeat and crop harvest goal.
- [ ] Final desktop/mobile QA: mouse/touch aiming, pause/resume, mute, level transitions, restart, audio, weather, boosters, score/time/harvest balance, test/admin UI absent, no console errors.
- [ ] Review assets and music/sound rights, platform policies, privacy/storage, original artwork, performance, and submission requirements.

**Do not remove these developer facilities prematurely during development.** This checklist is a release gate, not a request to disable them now.
