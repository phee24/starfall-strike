# AI-Powered Workflow Story: Starfall Strike

## What this is

Starfall Strike is a 75 second space shooter built for the Cloud9 x JetBrains hackathon, Category 3 (Event Mini Game). This file is an honest account of how it was built, for the Best AI-Powered Workflow Story bonus. It replaces Skyline Flick, a 60 second aim trainer, in the same submission.

## The workflow, as it happened

The game was built with the help of an AI coding agent working inside this project. The agent wrote the game code (one self-contained HTML file, vanilla JavaScript, canvas 1280x720), the documentation, and the automated tests, based on a detailed written specification from the developer: game rules, scoring formula, palette, file list, and test plan.

The developer (Efendi Saputra) did not sit at an IDE and type this code by hand. The honest version is: the spec was written by the developer, the AI agent implemented it, and the agent then verified the result with automated tests (mechanics suite 22 of 22 checks passing twice, headless browser playthrough with real mouse input, console error checks, and a recorded gameplay trailer). The developer reviewed the result, rated it 5 stars, and owns the design decisions.

## Tools used

- **AI coding agent**: implemented the game from the spec, wrote the tests, ran them, and fixed what failed. The agent worked in the project directory, so every file it produced is visible in the git history.
- **Headless Chromium + Playwright (playwright-core)**: used for automated QA, loading the page, playing with real mouse input, checking for console errors, verifying the score and end screen, and recording gameplay through a CDP screencast.
- **WebAudio**: all music and sound effects are synthesized live in the browser, no audio files. The mix intensifies every wave and during the boss fight.
- **GitHub + GitHub Pages**: the repo holds the game and this showcase, and the live demo is served from Pages so judges can play it with no install.

## What the AI did well

- Turned a long, precise spec into a working game in one pass: waves of alien spider minions, a Void Octopus boss with a tracking eye and eight tentacles, laser levels 1 to 5, combo multiplier, hit-stop, screen shake, and a dynamic audio mix.
- Wrote tests that caught real issues before release, for example a crash bug found during QA and fixed before the trailer was recorded, and a trailer defect (a 10 second empty victory lap) caught by frame audit and fixed before the video was sent to the developer.
- Kept the project dependency free: vanilla JavaScript, no libraries, no network calls, which keeps the game fast and booth ready.

## What needed human judgment

- The game design itself: round length, scoring numbers, difficulty, and the booth requirements (clean reset, one mouse, no install, finish in under two minutes) came from the developer, informed by the hackathon rules.
- The honesty boundary: the showcase must not claim IDE or tool usage that did not happen. This game has no Rider project files and was not built inside a JetBrains IDE. The AI workflow is the real story here: spec, agent build, automated verification, human review.
- Final checks: the developer decides whether the game is fun enough and whether the demo video represents it fairly. He rated the finished game 5 stars.

## Why this workflow fits a booth game

A booth game needs a tight loop: spec, build, test with real input, fix, repeat. The AI agent closed that loop quickly because the tests run the actual game in a real browser instead of relying on manual playtesting alone. The result is a game that was played end to end by an automated player before any human tried it, and the same test setup can re-verify the game after any change.
