# A controller that learns the current game

**Proposal for the next phase. No implementation or score yet.** The aim is first place on sixteen unseen games. The main hypothesis is that an agent can earn more by discovering a few reliable relationships between controls and game progress in the first minute than by spending the whole episode asking a model for the next action.

The design starts with the [public results](public-work.md) and targets three recurring failures. Agents fail to start, execute actions against stale scenes, or repeat behavior that makes the screen change without moving toward the goal.

## The decisive experiment

Compare three ways to use **the same model**, prompt information, visual budget, permitted tools, games and real-time clock.

| Arm | Control authority | Question |
|---|---|---|
| A. Direct | Model chooses one valid action. Only essential validation, reset and release logic are shared. | What does the model already know? |
| B. Timed | The same model may issue short multi-step programs. It can plan while they execute. | How much is lost to waiting and premature replacement? |
| C. Feedback | In addition to B, the model can select and parameterize a reusable visual controller. It must demonstrate the relevant observation and action effects. | Does acting on fresh pixels provide a further gain on unfamiliar games? |

Keep the menu handler and known-game routing policy identical. No branch may use a title, sample ID, game index, hardcoded screen coordinates, asset fingerprint or known trajectory. Compare all three first on development games. Confirm the winner against the strongest simpler arm on unseen families. If C only wins on familiar games, keep B and investigate its worst unseen losses. Keep A if even B fails.

## Runtime responsibilities

```mermaid
flowchart LR
    O[Observation and brief] --> E[Episode state and input history]
    E --> V[Fast visual features]
    V --> C[Active controller]
    E --> Q[Latest useful frames]
    Q --> P[Background planner]
    P --> T[Check proposal on recent evidence]
    T --> C
    C --> G[Single action arbiter]
    E --> G
    G --> A[Validate and return one tool]
    A --> R[Next observation and execution report]
    R --> E
```

The synchronous path decodes, updates state, chooses an action and returns. It never waits for a model token. One process owns the action stream. A background worker reads immutable observations, writes proposals to a bounded queue and cannot emit inputs. Keep one outstanding planner job initially. Drop superseded frames instead of accumulating a backlog.

### State that must be explicit

| Record | Fields to keep | Reset rule |
|---|---|---|
| Episode | Local generation counter, brief, dimensions, timing, active scene and goals | Replace on game boundary. Increment generation before accepting messages. |
| Action history | Decision frame, requested program, accepted frame, active interval, held set, refusal, release, observed effects | Clear on episode reset. End active intervals on drops and replacements. |
| World estimate | Camera shift, moving regions and tracks with uncertainty, grid geometry, pointer, scene anchors, likely player, text and counters | Reacquire on scene changes. Keep only confirmed maps within the same episode. |
| Skill proposal | Generation, source frame, scene, goal, target anchor, evidence, controller parameters, permitted outputs, expiry, stop and success conditions | Discard on mismatch, unreachable target or expiry. |
| Progress | Best supported milestone, recent rate, idle trend, confirmed attempts and conflicts, time since last improvement | Reset for each game. Split attempts after a verified restart. |
| Session | Loaded weights, caches, fixed libraries. Optional bounded aggregate statistics only in a separate experiment. | Game-specific images, directions, pointer targets, actions and stale model responses never carry into the next game. |

Use the [harness timing model](harness.md) to align evidence. Never assume that the newly acknowledged action caused the accompanying image. Reconcile accepted state first. Use the most recent time-stamped strip for motion, and preserve native resolution for small controls. A simple replay should reconstruct the same decision from frozen observations, planner messages and simulated completion frames.

## How the ten minutes are spent

These are initial time budgets for testing. A new scene can return control to an earlier stage. Never wait for a timer when evidence is already sufficient.

| Game time | Primary work | Transition test |
|---|---|---|
| 0–3 s | Extract objective, controls, start and restart conditions from the brief. Inspect the full screen for a matching control. Launch the first interpretation asynchronously. | One explicit start action with a visible response, or evidence that play has already begun. |
| 3–15 s | Resolve menus and tutorials. Use distinct reversible probes. Compare motion during neutral intervals and action intervals. | A controllable target or a confirmed interaction. Suppress repeat clicks while a transition is pending. |
| 15–60 s | Test direction, response delay, speed, press versus hold, pointer semantics, and one plausible progress signal. | A reproducible action effect and one short objective-directed policy. |
| 60–180 s | Compare at most a few plausible tactics. Preserve the best verified configuration. Get the planner to explain repeated failures using paired images. | A useful policy or a specific unresolved failure. |
| 180–540 s | Exploit the working tactic, adapt to new levels, repair failures and search where returns have flattened. | Trigger review on evidence of a new obstacle, exhausted resource, repeated death or inactivity. |
| Last 60 s | Favor actions with time to pay off. Close a level or transaction. Continue a surviving run if restarting would destroy its value. | Stop speculative long plans with no path to progress before time expires. |

### Learn the controls by testing predictions

1. Parse **what**, **how**, **hazards**, **success signals** and **irreversible actions** from the brief. If any are missing, leave them unknown. A named key indicates availability. Confirm that it works on this screen.
2. Estimate background change over a safe short interval. A survival game can require immediate action. In that case compare already-observed motion across brief-directed actions instead of deliberately idling.
3. Predict one local consequence. For example, a short right press should move the player or scroll scenery left. Compare motion against global translation, static UI and passive drift. Use the accepted action interval plus a settling window.
4. Repeat in reverse only where safe. Store the effect, reliability, latency, distance and whether release is needed. If two possible player tracks remain, choose a low-cost action whose predicted effects disagree.
5. Require a goal-related change before promoting the tactic. A moved cursor, camera pan or animation proves input delivery at most. Penalize attempts that repeatedly move without progress.
6. Once the same prediction fails repeatedly, lower confidence, reacquire the scene, then try the next tactic. Avoid resetting a working controller on a single flash.

## Reusable control skills

Choose by what can be observed and controlled. These mechanics are general tests. The hidden titles remain unknown.

| Situation | Evidence and policy | Failure tripwire |
|---|---|---|
| Menu or modal | Ground a brief-supported button with a full-frame view and a crop. Verify visual feedback after one click or key. Remember successful transitions by scene for this episode. | Same menu plus accepted input. Try an alternate localized target. Avoid destructive settings or quit controls. |
| Moving target or threat | Estimate background flow, associate blobs across timestamps, find the object responsive to keys, predict positions at the expected application frame. Steer toward goals and away from hazards. | Track loss, camera ambiguity, collisions or repeated misses. Shorten forecast and release unsafe holds. |
| Continuous steering | Estimate path center and tangent at several lookahead distances. Fit movement inertia from recent responses. Enumerate short steering alternatives, penalizing boundary crossings and oscillation. | Falling survival or progress, large model residuals. Reduce horizon and return to reactive steering. |
| Discrete grid | Infer cell pitch, traversable boundaries, player, resources and reachable targets. Confirm one step, update blocked edges and search a short path under remaining resource cost. | Input ignored during animation, new layout or resource cost with no displacement. Wait for settlement and remap. |
| Platform movement | Probe a jump while grounded. Estimate landing time and horizontal travel from a strip. Commit to a short chord and release. | Wrong gravity or no grounded state. Relearn from new observations before repeating. |
| Aiming and firing | Use pointer calibration and confidence-weighted lead. Keep movement and firing together in the full input state. | Cursor drift, reload prompt or lost target. Reacquire and avoid holding through menus. |
| Drag, matching or placement | Detect candidate objects and destinations. Model selection, hover, drag, release and verification as distinct phases. | No changed destination after release. Try the supported alternative interaction once. |
| Economy or defense | Ground resource costs and buildable areas. Verify a changed tile, persistent new building or altered rate after an action. Track threat direction separately from resource value. | Income increases without purchases or defense. Change target and require local evidence. |
| Static puzzle or card table | Wait for animations, extract objects or cells, maintain a reversible move graph, prefer informative legal actions and remember rejected pairs. | Repeated state with no new options. Ask for a different interpretation before disturbing the board. |
| Unknown interface | Keep only brief-supported controls, one observed objective and conservative probes. Fall back to the direct actor when skill confidence is low. | Novelty without goal progress. Review the full frame for missed instructions or a paused state. |

### A controlled alternative to free-form controller generation

The planner initially chooses from these skills and emits bounded values for regions, target descriptors, gains, lead, key chords, duration, vetoes and stop conditions. It can request a closer look at a crop. Accept only a valid structured proposal with a source frame and episode tag. Reject executable text. This keeps replay, validation, timing and rollback straightforward.

For a new proposal, evaluate its observations over a short retained sequence. It must find its anchors on more than one compatible frame, propose legal actions and stay within time. This checks visibility and consistency. A replay of old frames cannot establish how a different input would have changed the world. Grant a short live trial when safe. Compare milestone evidence with the previous tactic and revert if progress or survival worsens. A new level invalidates the old comparison.

## Arbitration and scheduling

Priority order for an ordinary decision is

1. Reconcile a new episode, lost inputs, refusal or scene reset. Reject delayed messages from the previous context.
2. Release a dangerous hold or take a high-confidence emergency action. Require more than generic motion or a frozen frame.
3. Preserve a still-valid committed action with `skip`, especially during a drag or jump. Interrupt only for a specific abort condition.
4. Ask a healthy controller for the action at the predicted effect frame. Correct for stale targets using fresh local measurements.
5. Apply a fresh grounded model action or a reversible probe. If the previous hold should stop, return a valid full release. If no change is needed, use `skip`.

Begin with a one-slot work queue, one recent full image, a small motion summary and at most two event crops. Test a planner refresh near 15 s during steady play and event-triggered refresh on scene change or stagnation. Start with a two-grid expiry for moving point actions, subject to tracking, and allow longer-lived scene plans only if their anchors still match. A stale plan may offer a goal but never a blind click. Compare equal image-token budgets.

Monitor moving percentiles of CPU time, actual applied grid delay, image prefill, generation, stale-plan rate and memory. If time slips, cancel superseded jobs, limit the number of images, shorten text and reduce planner frequency. Recover gradually after latency stabilizes. Avoid independent controllers simultaneously increasing and decreasing request rates.

## The research bet beyond public forks

**Learn a small predictive model within each episode.** Fit local relationships for displacement per key, camera motion, momentum, turn cost, response delay, and acceptance of clickable targets. For each active mechanic, compare predictions for a few legal short programs against the latest goal, constraints and uncertainty. Keep the reactive policy when data are weak. Refit or discard the model on a new level.

For example, if the visible player drifts right after release, maximum left input at the edge can be too late. Predict its position four to twelve frames ahead under coast, tap-left and hold-left. Choose the smallest input that keeps the projected trajectory on the path. Log prediction error and collision risk. Test against simpler proportional steering under the same latency.

A second bet is **transfer of procedures**. Compare a full reset with carrying only aggregate calibration statistics such as the reliability of motion tracking under scrolling or which test distinguishes tap from hold. Never carry raw screenshots, action sequences, game identity or numeric rewards across titles. Permute game order and include cold starts. Drop the feature if gains reverse under order changes or earlier failures contaminate later play.

A learned ranking model is a later option if traces reveal a repeatable error. Train only on cleared development sources. Rank a small set of legal actions or localize a control, with an abstain option, then compare against the exact same proposal set without learning. A new backbone, larger context, more controllers or an extra model call must each earn its cost on [held-out play](validation.md).
