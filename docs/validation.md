# Testing for transfer to sixteen unfamiliar games

This is a proposed protocol. The first milestone is a trustworthy result on unseen external games. We have no official private scores, independent local measurements or qualified external suite yet.

## Four different kinds of evidence

1. **Protocol tests** answer whether the agent observes, schedules, cancels, releases and resets correctly. Synthetic timelines have known answers.
2. **The four Kaggle samples** exercise the real interface. They are public, correlated with public submissions and excluded from final scoring. The [Data tab](https://www.kaggle.com/competitions/generalist-gaming-agent/data) says local practice runs return no score. Inspect progress visible in the game and record diagnostics as proxies only.
3. **Independent external games** can give reproducible, game-specific numeric outcomes. Use a separate trusted judge that never sends scores, internal state or identities to the agent. This is where to compare architectures.
4. **Kaggle public reruns** confirm packaging and behavior on a different mix. The aggregate includes four known games. It is never a substitute for an untouched panel or the final private result.

## Samples as tests of skills

Based on the [published game registry](https://www.kaggle.com/competitions/generalist-gaming-agent/data?select=games.json). Viewports below are for fixtures only. Read the actual dimensions on every call. Hide the optional metadata in the agent test. Repeat with a changed sample name and compare decisions.

| Sample | Goal and controls | Diagnostics and regressions to catch |
|---|---|---|
| Asteroid Capitalist, action, default 1600 × 1000 | Earn money through kills while surviving. Start via Play, fly with movement keys, aim with the pointer and hold fire. Re-enter via the menu after losing all lives. | Time to reach play, time to a confirmed hit, target lead error, simultaneous movement and fire, loss of aim under scrolling, held fire on a menu. |
| Blarglike, adventure, default 1600 × 1000 | Navigate a dungeon, collect food and batteries, descend. Progress combines floor and nutrients. One arrow press per move, including costly wall bumps. Animation can swallow early inputs. A terminal message permits R. | Confirmed moves per press, wall bumps per route, battery spent per pickup, new floor detection and avoiding premature restart. Zero motion is normal between turns. |
| Cavebots, strategy, 1600 × 900 | Keep the Core alive in one battle or win by destroying the rival base. Click to dig, right-click to move the Core, hover and use building keys, scroll the map. Cursor near an edge moves the camera. A new battle starts its own survival clock. | One verified dig and construction, normal versus passive energy gain, local confirmation of a purchase, stable camera, first-defense time and longest observed survival. Never add battle lengths together. |
| Off Line, racing, 640 × 640 with centered playfield | Maximize time on the track. Space starts or retries. Steer with arrows, seek healing and avoid hazards. | Effect-frame delay, distance from path, response after releasing a turn, uninterrupted tracking, time until a real retry. Use live pixels even when the local course repeats. |

For each sample run a one-minute smoke test, a full game and a controlled lag test with 0, 1, 2 and 4 extra frames. Save attempt-level timelines and the terminal reason locally. Repeated attempts on a deterministic course do not provide new game families.

## Build an independent evaluation panel

| Candidate source | What exists | Admission or exclusion decision |
|---|---|---|
| [Teddy Brown practice pack](https://www.kaggle.com/datasets/teddybrown414/gga-practice-pack) and [V4 runner](https://www.kaggle.com/code/teddybrown414/gga-score-your-agent-on-14-more-games-offline) | Fourteen browser games, briefs and external readers. Includes grid puzzles, shooting, platforming, defense, incremental play, card play, driving, golf and rhythm. | Start as diagnostic development material. The [reported problem cases](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/766155) need fresh tests on the installed version. |
| [Open Jam dataset](https://www.kaggle.com/datasets/alexchilton/gga-open-jam-games-test-set), [original runner](https://www.kaggle.com/code/alexchilton/gga-open-jam-games-test-set-runner) and [41-game arena](https://www.kaggle.com/code/mansiaggarwal88/gga-practice-arena-test-agents-on-41-open-games) | Arena V2 uses the same underlying open-jam source. Its historical analysis describes 45 games over multiple runs. | Treat as a single source. Compare exact versions, exclusions, durations and readers. Never count 41 + 45 independent games. |
| [GameWorld](https://gameworld-project.github.io/), [Game2Player](https://game2player.github.io/), [AFK-Bench](https://autopilot-harness.github.io/) | Additional candidates and task definitions from research, subject to actual availability. | Check licenses, network requirements, input interface, task duplication and scoring compatibility first. Hold back entire origins for a second source if possible. |
| [Independent implementations](research.md) | Clock analogues, synthetic scenes and remapping tests. | Use for a narrow regression or a stress test. Keep their scores separate from full games. |

### Qualify the judge before evaluating a policy

1. Record canonical upstream source, commit, license, author, engine, code family, assets, control style, objective, seed, viewport, duration, reader version, idle behavior, metric direction and reference. Audit public and reproducible access. Leave an item out until rights and operation are clear.
2. Confirm rendering, keyboard and pointer focus, time advance and terminal behavior offline. Require repeated idle runs plus an independently verifiable, progress-making trace on that external game. Score must respond in the expected direction. Check that passive progress is accounted for.
3. Mark a failed load, broken reader, nonfinite output or missing reference as **invalid environment** and keep it separate from agent failures. Fix or exclude before opening comparisons. A valid environment where our agent does nothing, stalls, crashes or times out counts against the agent. Never remove a hard game simply because the policy failed.
4. For `bounce_back` check for black output, for `pulsegrid` check start transitions without unavailable audio features, and for `a_dark_room` verify the reader changes after known progress. Recheck these [participant reports](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/766155) on the pinned version. Version any repaired external reader separately and rerun every compared arm.
5. Validate each external score floor and reference before seeing candidate results. Use an idle-adjusted capped ratio for higher-is-better scores. Require reference above floor. Give lower-is-better metrics a declared directional transform and validate both endpoints. If the scale is weak, report matched raw improvement and milestone success separately. Do not fit a denominator to a candidate's best run.

### Freeze the split

- Cluster by upstream code, assets, near-duplicate UI, level generator, control mechanics and shared walkthrough or solver lineage. Different seeds, resolutions, skins, ports and repeated tasks of one title stay together. Stratify by engine and inspect the underlying games for duplication.
- **Target if available** is at least 48 independent groups, with 16 development, 16 comparison and 16 sealed final groups. Balance action requirements, real-time pressure, menu depth, viewport, scrolling, resource management, sparse rewards and source. Reserve unfamiliar combinations and at least one source shift for the sealed set where feasible.
- Before tuning, record the grouping rationale, fixed shuffle seed, manifest digest and immutable panel IDs in private storage. Use blinded aliases for comparison. Never give aliases to the policy. If only 32 qualified groups are available, use eight development, eight comparison and sixteen sealed. With fewer, keep the largest credible holdout, publish the shortfall internally and widen uncertainty. A lack of groups cannot be repaired with extra seeds.
- Permit rich inspection on development only. Comparison reports show paired totals and predefined slices. If examples are opened for debugging, move those groups permanently to development and replenish before drawing another confirmatory conclusion.
- Freeze the final pair and one fallback before a single sealed round. If a serious defect appears, retire the exposed panel after documenting the failure. Further tuning makes that panel development data. No claims of an untouched test on reuse.

## Experiment ladder

| Stage | Initial size | Required evidence before promotion |
|---|---|---|
| Contract | Synthetic cases plus recorded legal test observations | Correct action schemas, bounds, stale-job rejection, held-state reconciliation, no uncaught exception, deterministic replay under a fixed timeline. |
| Smoke | Four samples × 60 s plus two fast and two slow development games | Agent reaches play where controls are explicit. Evidence log explains every failure and unnecessary override. |
| Screen | Eight development games × 2 min × two arms, one paired draw | Mechanism actually fires. Drop an expensive change with no improvement in its named diagnostic. No final ranking from short trials. |
| Confirmation | 16 comparison games × 10 min × three paired repeats × two arms | Estimate paired mean, uncertainty, coverage, severe regressions, lag and resource cost. Expand if still uncertain and the decision matters. |
| Full-session rehearsal | 32 sequential full-length external/sample episodes in one instance | No stuck inputs, stale cross-game plans, failed games from infrastructure, time overrun or sustained memory growth. Include start, recovery and teardown. |
| Sealed selection | Up to three already frozen candidates on the untouched panel, sessions interleaved | Choose a robust first entry and a complementary second using the policy below. No targeted fixes learned from panel contents. |

Budget matters. One 16-game arm costs 160 minutes of simulated play. The confirmation row costs **16 hours** of nominal play before overhead. One 32-game session costs 5 h 20 min. The eight-game screen costs 32 minutes. A three-candidate sealed round with two repeats each costs 16 hours. Split independent evaluation into notebook-sized jobs with balanced order. Preserve full sessions separately to test memory and cold starts. Nominal GPU hours give a lower bound on occupied time. Check live quota separately.

### Minimum test matrix for the contract

- Timing boundaries at 99/100, 149/150 and 199/200 ms with handout lags of two, one and zero frames respectively. Compare calculated application frame with `last_action`. Include slow rendering, duplicate images and nonuniform history.
- Valid and invalid key names, ninth simultaneous key, empty and 201-step sequences, omitted durations, both duration units, out-of-bounds coordinates, held modifier plus scroll, zero wheel deltas and right clicks. Static validation can succeed before a held-state refusal.
- Timed program plus skip, wait with and without full release, cancellation mid-drag, watchdog release, dropped input, page reload, agent exception, 90 s missed call and late worker result. Simulate timeouts cheaply before a real rehearsal.
- Episode reset, repeated first observation, dimension changes, identical menus in consecutive games, camera pan, stationary puzzle, tiny moving sprite, death overlay, held restart key and disappearing text. Include a delayed proposal from the previous game.
- Keep an untouched control trace for each regression and compare the complete accepted input timeline. Any replay-based improvement must survive live play.

## Estimation and promotion

For each game, interleave A/B and B/A by seed, session and device. Use the same game seed, brief, resource envelope and model sampling seed when supported. Pairing does not force identical clocks. Record drift and completion order. When session memory is enabled, pair complete ordered sessions. Repeat in reversed and permuted orders. A naive game-level interval can miss dependence across games in a session.

1. Average each game's paired score differences across repetitions. If several titles share a family, preselect one representative or aggregate inside that family. Give each independent unit equal weight. Report the raw table, paired mean, median, wins/ties/losses and count below 0.05. Report exact zeros and capped outcomes as well.
2. Run a paired cluster bootstrap with 10,000 resamples and a recorded seed. Draw the same family indices for each candidate, preserving repeats within units. Report the 2.5th and 97.5th percentiles. For session effects, report whole-session differences and a separate block analysis when enough sessions exist. Treat small-panel intervals as descriptive.
3. Check leave-one-family-out means, fast/slow and pointer/key slices, worst four games on a sixteen-game panel, fraction reaching play, time to first substantive milestone, time stalled and false restarts. Track the active controller's share of actual play and model requests discarded as stale.
4. Proposed promotion rule for a costly change is mean gain at least **0.02** and a positive lower 95% bound on the predeclared comparison, without a reproducible critical regression. One extra rescued game from 0 to 0.32 would equal 0.02 on sixteen. Require wider coverage or a second panel if one game explains the gain. Cheap reliability fixes may qualify by eliminating a confirmed failure without material score loss. Preserve uncertainty if evidence is weak.
5. Prefer the simpler candidate for an unresolved comparison. Confirm only the shortlisted change with fresh games or a prespecified repeat budget. Do not repeatedly inspect results and stop at the first favorable interval. This internal threshold sets the minimum useful improvement. Estimate statistical power separately.

**Why the public board cannot do this job alone.** If our run SD were 0.02, a normal approximation for two independent means at 5% two-sided size and 80% power needs about `2 × (1.96 + 0.84)² × SD² / effect²` runs per arm. That is about 7 for 0.03, 16 for 0.02 and 63 for 0.01. Actual SD, dependence and selection matter. Three repeats expose instability but cannot certify small gains. Spend submissions on large differences and final packaging.

## Choosing two complete agents

First filter for eligibility, repeatability and full-session reliability. A is the strongest lower-tail-adjusted candidate. For B, compare each candidate with A on **the same simulated panels**. On each draw sample sixteen game groups, compute one mean per candidate, then take the larger of A's and B's means. Summarize expected maximum, tenth percentile of that maximum, uplift over A alone, and how often B wins. Also report matched failure overlap and the result when a whole source is removed.

For example, on two games A scores [1, 0] and B [0, 1]. Both means are 0.5. The pair earns 0.5. Negative correlation helps only when a different mix can make one entire policy stronger. The resampling exercise measures sensitivity to plausible panels. It gives neither a winning probability nor the true distribution of private games. If a weaker alternative never helps, two eligible versions of a robust family may be preferable. Set the final choices explicitly in Kaggle.
