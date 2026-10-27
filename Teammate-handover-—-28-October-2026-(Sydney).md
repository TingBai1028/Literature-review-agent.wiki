## Completed and merged

The latest task was to ensure paper dots stay inside their topic boundaries after map generation, then open a PR and prepare this handover.

- PR: **[Keep paper nodes inside cluster outlines — #45](https://github.com/TingBai1028/Literature-review-agent/pull/45)**.
- Branch: `fix/cluster-node-boundaries`.
- Commit: `3bf0bea` (`fix: keep paper nodes inside cluster outlines`).
- Base at creation: `main`, commit `0ee13b7`.
- PR scope is exactly two files: `frontend/src/layout.ts` and `frontend/e2e/cluster-boundaries.spec.ts`.
- Final GitHub verification reports the PR is **MERGED**. It was merged after creation while this handover was being prepared; this agent did not merge it. No backend or provider configuration changes are included.

This is a local handover for forwarding to the teammate. It is excluded from Git by the existing `.git/info/exclude` rule `docs/HANDOVER-*.md` and is **not included in the PR**. The older `HANDOVER-2026-10-27.md` contains outdated branch/provider/task state; use current code and this document for the latest state.

## What changed and why

The old cluster outline used a smoothed curve through hull-edge midpoints. At sharp corners that curve could cut into the cluster, leaving paper dots outside. It also ignored the citation-dependent node radius, so larger dots could protrude even when their centres were inside.

`blobPath` now builds a rounded outward offset of the settled convex hull:

- Margin is the largest paper radius in that cluster plus the existing cluster padding.
- Parallel outer edges join with circular arcs instead of an inward-cutting smoothing curve.
- Duplicate positions are removed before computing hull edges, avoiding zero-length normals.
- Empty groups return an empty path; coincident/single-point groups use a circle; two-point or collinear groups use a capsule.

The outline encloses each paper's full disc, with room for the visible selection ring. Paper positions, force simulation, cached coordinates, clustering membership and scientific findings are unchanged. Existing saved maps get the new outline when the frontend refreshes; no analysis or model call is needed.

The circles containing question marks or exclamation marks represent gap annotations. They can legitimately sit between papers in different topics. The containment requirement and tests apply to **paper nodes**, not every SVG circle on the map.

## Verification completed

| Check | Result |
| --- | --- |
| Production build, `npm run build` | Passed |
| Full Playwright suite, local Chrome | **24 passed in 52.1 s** |
| New standalone SVG geometry regression | Failed with the original implementation; passed with the fix |
| New completed-map desktop/mobile checks | Passed across All, Connection graph and Gap graph; saved positions stayed unchanged |
| Three saved real maps with both connections and gaps | **150 paper nodes checked, zero outside their own cluster boundaries** |
| Git whitespace check | Passed |

The geometry regression samples the node circumference plus its selection ring using the browser's `SVGPathElement.isPointInFill`. It covers a large singleton, coincident positions, separated pairs, collinear papers, an acute triangle and a large interior paper. Completed-map tests additionally use the actual rendered SVG transforms and temporary sample-mode APIs.

Browser plugin was unavailable, so verification used the repo's Playwright tooling with installed Chrome. Desktop viewport was 1536 × 1024; mobile was 390 × 844. No browser runtime/console errors were found in the new flow checks. No paid model calls or real research regeneration were performed.

Python tests were not rerun for this frontend-only geometry change. The earlier setup audit passed 517 tests on its snapshot; do not describe that as a fresh Python run for this PR or assume it covers later backend changes.

Local evidence (available on the current machine, not committed):

- `/private/tmp/litagent-boundaries-real-desktop.png`: screenshot of a real saved map with corrected outlines.
- `/private/tmp/litagent-boundary-check.mjs`: read-only saved-map inspection script; assumes this machine's repo path and local Vite server.
- Playwright artifacts under the OS temporary directory, `litagent-ui-qa/playwright/`; later runs can replace them.

## How to review or reproduce

From another checkout with no uncommitted work, use the merged version:

```bash
git fetch origin
git switch main
git pull --ff-only
```

The original fix commit is `3bf0bea` if you need to inspect its exact scope. Install dependencies following the README, then:

```bash
cd frontend
npm ci
npm run build
PLAYWRIGHT_CHANNEL=chrome npm run test:e2e
```

For only the new regressions:

```bash
PLAYWRIGHT_CHANNEL=chrome npm run test:e2e -- cluster-boundaries.spec.ts
```

Chrome must be installed for that channel. Alternatively install Playwright Chromium and omit `PLAYWRIGHT_CHANNEL=chrome`. The tests launch and clean up temporary sample APIs; they do not generate findings with a real model.

For a manual check, open a saved map at the local frontend, refresh, switch among All / Connection graph / Gap graph, and select a paper. Its body and selection ring should both fit within its own topic outline. Try desktop and phone widths. Do not click generation or feedback actions in real mode merely to verify geometry; reading a saved map is sufficient.

## Current local services and working state

At handover the main workspace is `/Users/yutingbai/lit-review-agent` on `fix/cluster-node-boundaries`, with the boundary fix committed and pushed and a clean tracked working tree. GitHub's final PR-state check confirms it is merged. The workspace was not switched back to main; no more implementation work is running.

Observed listeners:

| Service | Address | PID snapshot |
| --- | --- | --- |
| Vite frontend | http://127.0.0.1:5173 | 94787 |
| Python backend | http://127.0.0.1:8000 | 94910 |
| Nightshift runtime | http://127.0.0.1:8088/v1 | 6420 |

These services were left running. Verify PIDs and analysis activity before restarting anything. The backend was not restarted for this frontend-only fix and may predate recent backend commits; Vite serves the changed frontend through hot reload. The production assets have also been rebuilt.

Other existing worktrees are `/private/tmp/litagent-judge-setup-pr` and `/Users/yutingbai/lit-review-agent-demo-fix`. Do not reset or remove someone else's worktree during cleanup.

## Context already on main

- PR #42 updated the checker to `openrouter/deepseek/deepseek-v4-pro-0813` through Nightshift's OpenRouter provider. The producer remains `nvidia/nemotron-3-ultra-550b-a55b` through Nightshift's NVIDIA provider. A DeepSeek key in Nightshift's OpenAI field does not configure that OpenRouter route; optional DeepSeek BYOK is configured in OpenRouter. This PR does not change or live-test those credentials.
- PR #43 added the sample-first judge setup, fixed the missing Docker provisioning import, documented real-mode provider requirements and added `python scripts/check_nightshift.py --grader`. Both Nightshift smoke commands make real model requests.
- PR #44 contains separate slow-checker/demo-readiness changes. It is already on main and is not part of PR #45. Read that PR/code before changing backend timing behavior.
- The UI already has header keyword search, a scrollable topic sidebar, Connection graph / Gap graph labels, quick votes and the floating feedback assistant. Thumbs-up records approval; thumbs-down immediately regenerates. Written feedback creates a new revision; paused updates retain the active graph and expose recovery actions.
- Historical real evaluation remains 50 papers, 7 connections and 31 **candidate** gaps. Do not confuse placeholder gaps generated by sample tests with real evaluation evidence.

## Next actions / remaining limits

1. PR #45 is already merged. Pull main in the teammate's checkout, then refresh or rebuild the frontend to use it. No backend restart is required by this fix. The running local Vite server already serves the corrected layout.
2. Outlines can still overlap other clusters, and long labels may need separate positioning work. This PR guarantees containment in the paper's own outline; it does not solve inter-cluster separation or label overlap.
3. Submission links need a final consistency check. The current README has URLs in both demo-video and slide-deck rows, but `metadata.json` still says `Added at submission` for both. Confirm the intended URLs and public viewing permissions, ensure the demo entry actually exposes the recording, then update metadata/checklist. These links were not opened or modified during this task.
4. The user will make the recording. The demo should show at least one real gap, both original source quotes and its coverage status. Do not create another local recording.
5. The earlier setup audit did not establish fresh Python dependency installation, a full Docker image build or successful live-provider generation. Sample first-run flow, exact-lockfile frontend installation from local cache and the sample `/run` request were verified. Continue testing those unverified paths only within the user's authorization.
6. Fast mode's retrieval target is currently documented in code as soft (300), with 50 displayed papers and a backup pool. The earlier question about retrieving 468 papers was not addressed by the outline fix. Do not claim a strict 300-paper cap was added.

## Preferences and data handling

- Continue in English unless the user requests another language.
- Keep validation offline: no paid model calls, research-data uploads or scholarly API calls without renewed authorization. Existing sample fixtures are appropriate for regression checks.
- Do not print, commit or share `.env`, runtime tokens, provider keys, raw research logs or cached source data.
- Preserve active analyses; an earlier user instruction was to wait for analysis to finish before restarting the backend.
- Do not send this handover by email/chat to another person without an explicit destination/instruction. It is written for the user to forward.
