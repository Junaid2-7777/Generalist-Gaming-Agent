# Runtime contract and failure tests

**Read from the [competition Data tab and its file explorer](https://www.kaggle.com/competitions/generalist-gaming-agent/data) on 20 Dec 2026.** The public bundle showed 725 files, 774.32 MB and API 1.3. Paths below are relative to that bundle. They locate the implementation inspected, since the explorer does not always preserve a nested selection in its URL. Recheck the version at the next download. We have not run the harness or observed a hidden episode.

| Where to look | Question it resolves |
|---|---|
| [games.json](https://www.kaggle.com/competitions/generalist-gaming-agent/data?select=games.json), `dataset_provenance.json`, `assets.sha256` | Sample registry, provenance and asset audit. Use the official data source. |
| `gga/protocol.py` | `Observation`, `Action`, `ToolSpec`, `rules`, `tools`, `validate`, keys and notices. |
| `gga/lockstep.py` and `gga/game.py` | Fixed-frame clock, `counted_frame`, `effect_point`, `pick_history`, load and stop allowances, best reading. |
| `gga/inputs.py`, `gga/agent_worker.py` | Input scheduling and state checks, local deadline enforcement and process isolation. |
| `gga/scoring.py` | Normalization and aggregation. Trusted evaluator logic. Ordinary sample play reports no official score. |
| `kaggle_evaluation/gga/gga_inference_server.py` | Loading `Agent`, API match, decoding observations, exception handling, ordinary output. |
| `kaggle_evaluation/gga_gateway.py` | Separate scoring environment, order, preallocated slices, timeouts and host-side retries. |
| `kit/` | Offline Playwright, Chromium and system dependencies for practice, plus compressed-tensors. No need to launch a game browser inside the scored agent. |

## Think in frames

Twenty game frames per second means **50 ms per frame**. A fresh action can begin only on the four-frame grid. That gives at most five new decisions per second, about 3,000 opportunities per full game, 96,000 over 32, and 384,000 simulated frames. A sequence can change input on intermediate frames. Its future actions were committed using older visual evidence.

The published timing description refers to a three-frame allowance. `game.py` discretizes elapsed time before scheduling. Let F be the observation frame, H the frame already run when it was handed out, R the frame reached when the reply arrived, L the elapsed wall seconds from handout, and B the index of the last processed grid boundary. With a handout anchor the implementation gives

```text
received = max(R, H + floor(20 × max(0, L)))
application frame = 4 × max(B + 1, floor(received / 4) + 1)
```

Without the anchor, receipt uses R. An already-processed boundary cannot be used again. This protects the real-time cost of deliberation even on a slow renderer. The observation's `last_action.received_frame` and `last_action.frame` are more useful than measuring just time inside Python. See also the [independent timing check](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/762744).

| F | H | L | R | Received | Earliest application assuming B = 25 | Why |
|---:|---:|---:|---:|---:|---:|---|
| 100 | 100 | 199 ms | 103 | 103 | 104 | Three elapsed frames |
| 100 | 100 | 200 ms | 104 | 104 | 108 | Arriving on the boundary misses it |
| 100 | 101 | 149 ms | 103 | 103 | 104 | One frame of handout lag |
| 100 | 101 | 150 ms | 103 | 104 | 108 | Wall time pushes it over |
| 100 | 102 | 100 ms | 103 | 104 | 108 | Two frames of handout lag |
| 100 | 100 | 60 ms | 104 | 104 | 108 | Actual renderer is ahead of the estimate |
| 100 | 100 | 440 ms | 103 | 108 | 112 | Slow rendering gives no free time |

Thus the optimistic limits are **strictly below** 200, 150 or 100 ms at zero, one or two frames of lag, assuming the renderer and boundary permit it. Do not target those limits. First engineering target for the synchronous branch is p95 below 50 ms and p99 below 90 ms including decode and checks. Track actual missed grids separately. These are proposed budgets, not measured performance.

### The attribution trap

Suppose a command chosen at frame 100 starts at 104. Frame 104 normally shows the game **before** that command, while the held state describes inputs **after** it. At 108 the screen can show effects of 104–107. A command chosen from 104 and just accepted at 108 cannot normally explain those four pictures. HTML or hover effects may appear sooner. Delayed animations can need several more observations.

Maintain an ordered record of accepted programs and actual start, end, replacement and release frames. Attribute each observed change to the active interval including any prior momentum. If the effect spans two commands, mark it ambiguous and wait or probe again. Never count a refusal as evidence that a key does nothing. This is important for both camera motion and failed restarts.

## What the agent can use

| Field | Interpretation and engineering consequence |
|---|---|
| `image` | Current JPEG. Work in native viewport pixels. Track crop origin, padding, resizing and the inverse transform for each model call. |
| `elapsed_s`, `frame` | Per-game time and frame. A return near zero after a later frame indicates a new episode. Also handle a first observation with empty prior action. Invalidate old jobs before issuing inputs. |
| `info` | Description, controls, remaining seconds, width, height, fps, grid size, watchdog and limits. Only samples include game ID, title and genre. Ignore those optional fields for policy decisions. |
| `frames` | Latest grid interval, oldest first, ending in `image`. Each item has elapsed time and JPEG. Avoid double decoding the last picture. A slow capture can repeat a picture. |
| `history` | Up to eight earlier pictures bridging a slow decision and the latest strip, time ordered and possibly subsampled. Use their times for velocity estimates. |
| `held` | Keys, buttons and pointer after the latest applied inputs. Pointer may be unknown after a navigation. Reconcile with expectations on each reply. |
| `program`, `program_left_s` | Remaining scheduled inputs and time. The last held state can outlast the intended motion. Distinguish intentional execution from a watchdog tail. |
| `last_action` | Previous tool, acceptance or error, wall latency, run, received and effect frames, replacement and dropped actions. Local `notice` values do not appear in evaluation. |
| `tools` argument | Live schemas for this viewport. Apply static validation and held-state checks. The model's proposed coordinates and key names are untrusted until checked. |

## All eleven tools

The [official protocol](https://www.kaggle.com/competitions/generalist-gaming-agent/data) defines valid names and ranges. `x` and `y` are integers from zero through width minus one and height minus one. Keys are printable ASCII or supported named keys and aliases. Uppercase letters alone map to lowercase keys. Use explicit Shift where required. Up to eight keys may be held, including existing holds.

| Tool | Required arguments | What to test |
|---|---|---|
| `click` | `x, y` | Optional button defaults to left. Check right-click and menu transitions. |
| `move` | `x, y` | Hover without clicking. Move away from edge-scroll regions after use. |
| `drag` | `x, y, x2, y2` | Optional `button` and `hold_ms`. Equal endpoints support a held click. Motion takes frames and release follows the final move. Let it finish. |
| `scroll` | `x, y, dy` | Optional `dx`. Each delta in [−3000, 3000], at least one nonzero, no Control or Meta held. |
| `press_key` | `key` | Optional `hold_ms`, default 100. A replacement can shorten a press. |
| `hold_keys` | `keys, duration_ms` | Nonempty chord. Check total keys and actual release. |
| `key_down` | `key` | Persistent input subject to later changes and watchdog. Track ownership. |
| `key_up` | `key` | Release the intended key and check the resulting state. |
| `wait` | `duration_ms` | Replaces running input. Set `release_inputs` true for a full release. Omitting that flag need not release persistent holds. |
| `sequence` | `steps` | One to 200 timed full input states. Validate every step and make release explicit. |
| `skip` | None | Preserve the program. No extension of its watchdog. |

Positive primitive hold/wait durations are 1–10,000 ms. A sequence step requires exactly one of `duration_ms` (0–10,000) or `duration_frames` (0–200). It specifies the complete key/button state and optionally both coordinates. A move-only step releases unlisted holds. Frame offsets use the rounded **cumulative** preceding duration, ties to even. Prefer whole frames for reproducible plans. The 200-step limit does not imply a ten-second total limit. The last state can persist for another 200 frames. Finish with a zero-duration empty state when release is intended.

**Example for a future test.** At frame 104 start right for three frames, right plus jump for two, then an empty state at offset five. A `skip` at 108 lets the release at 109 happen. A replacement at 108 can interrupt the jump. Check the trace against these outcomes before trusting navigation experiments. A refused tool, like `skip`, leaves the prior inputs running. Dropped programs after navigation, relaunch or input failure instead require reacquiring the scene and held state.

## Notebook lifecycle

1. Attach the competition data and every wheel, weight, tokenizer and configuration needed offline. Use a matching harness/server API. Resolve actual mount paths and inspect the notebook accelerator. Use plain local inference or a background localhost engine.
2. The notebook writes `/kaggle/working/agent.py` with `Agent.__init__` and `Agent.step(obs, tools)` returning an `Action`. Ordinarily one instance serves the sequence of 32 games. Bound memory, terminate stale work and tolerate process restarts.
3. The final cell imports `GGAInferenceServer` from `kaggle_evaluation.gga.gga_inference_server` and calls `GGAInferenceServer().run()` unconditionally. If a rerun branch is necessary, use `run_local_gateway()` in the ordinary branch. See the [starters](https://www.kaggle.com/competitions/generalist-gaming-agent/code).
4. An ordinary Save & Run All must finish and produce `submission.parquet`. That file is a placeholder. Its successful creation proves packaging only. The scored rerun runs the gateway separately. Check [notebook FAQ](https://www.kaggle.com/docs/competitions#notebooks-only-FAQ) and [debugging](https://www.kaggle.com/code-competition-debugging).
5. After authorization to compete, submit the exact saved version in the viewer. Save receipt, UTC, version, artifact manifest and status. Expect about six hours to score, plus any queue. Check failures before using another daily slot.

| Constraint | Meaning |
|---|---|
| 15 minutes to listen | Includes installs, imports, engine and constructor. Start a single timer at notebook entry. Prefer an operational CPU path while the model warms. |
| 90 seconds per decision | Hard maximum. In scoring, timeout ends that game with progress so far. An exception or unusable return degrades to skip. Local workers can report a timeout and continue, so make that a failed rehearsal. |
| 320 minutes nominal | Five hours twenty minutes of game time before loading, slow rendering, recovery and other overhead. Server readiness precedes play. |
| Gateway defaults | Published gateway allows 8 hours total with 300 s held back, defaults to 600 + 240 s per game including load and stop, and the game reserves 30 s to close. 32 × 840 = 26,880 s, or 7 h 28 min, within 28,500 usable seconds. Slices are fixed in advance and can be scaled. Host settings can override these defaults. The notebook cap remains 9 hours. |
| Failure domains | A failed call can end an episode and require recovery. Host-side game/browser crashes may get a same-seed replay if budget permits. A repeated crash can score zero. Never rely on retries. |

### Local smoke test for the implementation phase

The [Data tab](https://www.kaggle.com/competitions/generalist-gaming-agent/data) specifies Python 3.11+, Playwright 1.60.0, Chromium and Pillow. From the private extracted dataset root in an isolated Windows environment, with a future agent at the indicated path, the PowerShell equivalent is

```powershell
python -m pip install playwright==1.60.0 pillow
python -m playwright install chromium
$env:GGA_HEADLESS = '1'
python -m gga.game --game off_line --agent .\path\to\agent.py --minutes 1
```

These commands are a future runbook. No installation of these game dependencies or game execution was part of the research. Use [validation](validation.md) for how to judge the run without an official score.
