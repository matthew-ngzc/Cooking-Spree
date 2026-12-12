# December 2026 Android audit

This review covers Android at commit [`7d449ab`](https://github.com/matthew-ngzc/Cooking-Spree/tree/7d449aba8953f490482ebb7f490634ede6865597). The [full HTML report](2026-12-13-android-audit.html) includes source links, evidence for each finding, and five illustrated architecture candidates. Open the report in a browser from a checkout or download the report and its [evidence folder](2026-12-13-android-audit-evidence/) together. GitHub shows the HTML source.

## What to address first

Protect device profile progress before publishing leaderboard scores. [ADR 0006](../decisions/0006-session-scoped-cloud-profile-sync.md) already defines the player's choice of device or cloud profile. The next planning decision is how to attribute existing local data when accounts are introduced. The gameplay fixes can proceed independently.

| Finding | Impact | Effort | Evidence |
| --- | --- | --- | --- |
| 01 · Applying a cloud profile can erase device progress | High | Large | Applying a synthetic profile reduced the local high score from 950 to 0. |
| 02 · Game completion sends separate statistics updates | High | Medium | A test adapter received three individual write requests after one game. |
| 03 · Pausing can break a scoring streak | High | Medium | The same two submissions earned 300 points without a pause and 200 with a pause. |
| 04 · Two expiries can push failures past the limit | Medium | Small | The staged game-over screen showed 4/3. |
| 05 · A pot caught finishing can prevent saving | High | Medium | A forced pause at the last tick produced a save-failure message. |
| 06 · A restore exception can lead to deleting a valid save | High | Medium | An injected failure produced a corruption dialog. Acknowledging it cleared the save. Clarify the intended retry behavior under ADR 0007. |
| 07 · Sign-in can stop without a recovery step | High | Medium | The offline emulator displayed “No credentials available.” Online onboarding remains unverified. |
| 08 · The menu can show a stale score | Medium | Small | The menu displayed 950 after the local value had changed to 0. |
| 09 · Chef Code lookup and stored field paths disagree | High when enabled | Medium | The expected nested fields existed in a sample document. The root fields were missing. |
| 10 · Dish submission needs lasting integration coverage | High | Small | The emulator showed the expected behavior when serving a matching dish and attempting to serve an unmatched one. |
| 11 · Synchronous saves need device measurements | Unknown | Small to measure | Fifteen emulator saves took 15.6 to 87.1 ms. Visible stalls on physical hardware remain unverified. |

## Emulator evidence

**Scoring after a pause.** Both runs served the same two dishes. The final scores differ by 100 points.

| No pause · 300 points | After a pause · 200 points |
| --- | --- |
| ![Kitchen HUD shows Score 300](2026-12-13-android-audit-evidence/control.jpg) | ![Kitchen HUD shows Score 200](2026-12-13-android-audit-evidence/lost.jpg) |

**Failure limit.** The run started at 2/3 with two orders about to expire together. The Game Over screen shows 4/3 in the top right.

![Game Over dialog with Failed 4/3 in the top right](2026-12-13-android-audit-evidence/expiry-after.jpg)

The unchanged debug APK ran on an isolated Android 16 emulator (API 36). A test driver set up orders, inventory and fault conditions. Profile checks used synthetic data. The audit also ran the standard Gradle unit suite (36 tests passed) and built the debug APK. The HTML report records the scope and limitations of each check.
