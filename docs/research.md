# Research that informs the build

The question for every reference is what we can test on a previously unseen game with one offline GPU. Papers, model cards and competitor accounts answer different parts of it. The numbers below are from the linked sources or calculations on their published tables. None is an estimate of our entry.

## The organizers' separate benchmark

[GG Agents](https://generalistgaming.org/), its [FAQ](https://generalistgaming.org/faq/), [method](https://generalistgaming.org/benchmark/) and [raw results](https://generalistgaming.org/data/results.json) help explain the research objective. The site allows session memory and describes a stronger normalization target than the competition page. Its human player scores **0.701**. A [host reply](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/765426) notes the difference. Kaggle normalizes against a human baseline and ranks on 16 held-out games. Setting a Kaggle target by dividing by 0.701 or treating it as a winning score has no justification.

I checked the published JSON, marked `placeholder=false`, initial release dated 21 Nov 2026. It contains 25 models and 48 settings with 32 outcomes apiece. The 17 language models use the organizers' Prime Agent harness. Eight decision models have one setting each. Only aggregate diagnostics are used here.

| Benchmark entry | Mean over 32 | Exact zeros | Capped games | What this tests |
|---|---:|---:|---:|---|
| GPT-6.2 Astra, low / medium / high | 0.2713 / 0.3323 / 0.2846 | 5 / 0 / 1 | 3 / 3 / 3 | Medium gains substantially with the same count at the cap. Look at the lower tail. |
| GPT-6.2 Sol, medium | 0.3295 | 2 | 4 | Similar total to Astra medium with a different failure profile. |
| Gemini 4 Hydrogen, high | 0.2729 | 0 | 2 | Getting off zero is necessary for coverage but insufficient for deep progress. |
| Jev 1.14 | 0.0595 | 12 | 0 | Strongest listed decision-model mean in that file. |
| Drex Max v1 | 0.0388 | 13 | 0 | Different setup from the 0.058 Kaggle starter. |

Across models with low and high settings, high exceeded low in 13 of 17. Of the six with all three settings, three peaked at medium, two at high and one at low. These are single published settings with different runtimes. They motivate a test of when to spend compute. They do not isolate the effect of extra reasoning. The hosted systems here are research comparators only. Scored play must be offline.

The project gives the title *Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games* in its [citation](https://generalistgaming.org/#citation). The site still advertised a forthcoming arXiv release at review time. I did not verify a standalone preprint. The [QuickGameBench summary](https://literature.quickgamebench.com/environments/generalist-gaming-agents.html) is useful for terminology and source discovery.

## Papers translated into experiments

| Source | Relevant evidence | Specific transfer test and limitation |
|---|---|---|
| [AutoPILOT, Zhao et al.](https://arxiv.org/abs/2611.28202) and [AFK-Bench](https://autopilot-harness.github.io/) | An agent can issue one action, a timed sequence, or a visual controller. The authors report 68.6% versus 38.3% real-time success against VISTA with the same backbone on their benchmark. | Reproduce the three **action interfaces** on the same offline model. Measure useful actions before a new plan. GGA only accepts new feedback at 5 Hz. Its continuous scores differ from task success. |
| [VISTA](https://arxiv.org/abs/2610.02200) | Retrieval of earlier observations supports visual reasoning and comparisons over time. | Preserve selected native frames and action-aligned before/after crops. Compare a short relevance-ranked history with chronological context at equal image tokens. Continuous storage would be expensive. |
| [ViCoR](https://arxiv.org/abs/2611.18723) | A main policy specifies what to watch for and a faster visual branch checks conditions. Its reported 680 ms reflex check would span several GGA intervals. | Turn recurring events into cheap predicates. Compare against blindly repeating an action and against requesting another model call. |
| [JoyTwin](https://arxiv.org/abs/2612.07498) | Planner and executor act concurrently on real-time 3D tasks. | Compare an asynchronous planner with exclusive action ownership to a synchronous planner. Measure stale-command errors, including when the planner takes over. |
| [Gamer](https://arxiv.org/abs/2611.18397) | Sparse deliberation, long-horizon control, keyboard and pointer trajectories. | Request reasoning on state changes and unresolved failures. Measure action latency and progress against periodic reasoning. Its training scale is outside this plan. |
| [Lumine 2](https://arxiv.org/abs/2612.02332) | Long sessions use fast recent information and slower persistent context. | Keep dense motion evidence for seconds and sparse decisions for minutes. Test menu navigation independently of continuous motion. Interface transfer is uncertain. |
| [GameWorld](https://arxiv.org/abs/2604.07429) and [project](https://gameworld-project.github.io/) | Verifiable task outcomes and separate computer-use and semantic controls. | Use environment-derived outcome measures only for independent **external** evaluation. Expose pixels and the GGA tools to the policy in either case. |
| [Game2Player](https://arxiv.org/abs/2611.24154) | Its authors report 568 verified games and 3,436 tasks constructed with player feedback. | A lead for additional holdouts. Audit origin, licenses, offline compatibility and duplicate mechanics. Use the repair loop to find broken readers before comparing agents. |
| [VideoGameBench](https://vgbench.com/) | Long, varied tasks beyond short reaction tests. | Measure time lost at menus and late-session stagnation. Different environments and time budgets limit score comparisons. |

No paper proves an advantage on Kaggle's private set. The highest-value comparison is whether a feedback-controlled policy beats timed sequences when the model, games, latency accounting and total wall time are fixed.

## Offline model shortlist

[Competition models](https://www.kaggle.com/competitions/generalist-gaming-agent/models) showed host pins for [Qwen3.8-27B-FP8](https://www.kaggle.com/models/mikedan7/qwen3-8-27b-fp8-official/PyTorch/hf-fp8) and [Qwen 3 32B FP8](https://www.kaggle.com/models/qwen-lm/qwen-3/Transformers/32b-fp8). A pin establishes discoverability. Verify that the exact model can process the visual input directly or use it only for reasoning over structured evidence. Model-page usage statistics lagged the notebook scores in this snapshot.

| Priority | Candidate | Why and what can rule it out |
|---|---|---|
| First end-to-end reference | [Gemma 4 31B quantized](https://www.kaggle.com/models/google/gemma-4/Other/gemma-4-31b-it-qat-w4a16-ct) via [the official starter](https://www.kaggle.com/code/martynaplomecka/gga-starter-gemma-4-31b-on-transformers) | Known packaging path and readable single-call behavior. Check actual license and access before choosing a final dependency. Measure action validity and menu grounding separately from pace. |
| First challenger | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Multimodal mixture of experts, Apache-2.0 label. Test native and an available compatible quantization. Verify the installed engine supports the image processor and the exact checkpoint on the RTX. [One visible two-tier listing](https://www.kaggle.com/code/alessandroflati/gga-qwen4-two-tier-agent) reached 0.343. This tells us little about matched latency or quality. |
| Strong public reference, conditional | [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), [Intel W4A16](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound), Kaggle [weight mirror](https://www.kaggle.com/models/dfranzen/intel-qwen3.8-flash-next-w4a16-autoround/Transformers/default) and [drafter](https://www.kaggle.com/models/dfranzen/albucino-qwen3-8-flash-next-drafter/Transformers/default) | Shared high-scoring family uses SGLang, a pennyroyal-v253 environment, speculative decoding and a [cache notebook](https://www.kaggle.com/code/ozertuu/gga-0-397-sglang-cache-builder). Intel points to the original terms. Confirm Qwen Community License 1.0, drafter, package and cache provenance separately. [Specific question](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/770253) remained open. Test cache misses and a no-drafter fallback. |
| Fast ranking control | [Drex Max](https://www.kaggle.com/models/nace-ai/drex-max/Transformers/v1) | Instead of a global option grid, compare admissible actions generated from the brief, localized point targets and short macros. Check that dynamic options preserve model semantics. |
| Specialist research only | [Lumine2-EN](https://huggingface.co/LumineResearch/Lumine2-EN) | The card labels it Apache-2.0 and distinguishes its evaluation from the original. [Participants](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/764170) report empty actions and menu issues. Admit only if it improves continuous control over a CPU executor with identical menu handling. |
| Hold | [NitroGen](https://huggingface.co/nvidia/NitroGen), its [dataset](https://huggingface.co/datasets/nvidia/NitroGen) and [human practice recordings](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/766753) | Gamepad mapping, source rights, altered environments, external access and [prize-use uncertainty](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/765399). No planned dependency. |

**Memory check.** The two Qwen cards distinguish main, active, n-gram and multi-token prediction parameters. Qwen4 lists 35B main with 3B active, plus 20B embedding and 2B prediction. Flash-Next lists 125B main with 6B active, plus 51B and 4B respectively. A 4-bit calculation on just 125B gives 62.5 decimal GB before extra tensors, scales, activations, vision, runtime workspaces or attention caches. The actual checkpoint may store components at different precisions or place them off GPU. Inventory file sizes, resident memory, host RAM, first image, concurrent peak, cache growth and initialization time on the target. Never infer fit from active parameter count.

**Serving comparison.** Pin the framework, drivers, wheel hashes, processor revision and attention backend. Measure cold launch three times, then end-to-end handout-to-application time on small, widescreen and tall frames. Sweep one versus two in-flight calls, context cap, image resolution and drafter. Keep the shortest context and simplest backend within paired performance uncertainty. If a large stack misses launch or starves actions, reduce concurrency and image cost before testing a smaller backbone. No setup should fetch a missing file during evaluation.

## Independent implementations and commentary

These are author accounts, useful for locating methods and failure cases. See the [commit-pinned repository register](evidence/repositories.csv) for additional approaches.

| Pinned source | What merits inspection |
|---|---|
| [Kite](https://github.com/shawny1b0609/generalist-gaming-agent/tree/b5a5b557162a25f7d39a7af1c58a90e14733e43e) and [replay gallery](https://shawny1b0609.github.io/generalist-gaming-agent/) | Reports 0.386 and distinguishes full sessions from short control tests. Useful model for storing evidence. |
| [AutoPILOT-inspired agent](https://github.com/cyber-winner/generalist-gaming-agent/tree/199d966ac5be85d16cb6c99e7781dd50e0ffafc0) | Reports V82 at 0.400 public while V94 reached 0.5097 on ten external games and 0.372 public. The author describes sample routing. Compare metric definitions and freeze a holdout before tuning. |
| [Observation-aligned coaching](https://github.com/Gloria-Deng/generalist-gaming-agent/tree/bef8853d793f917dcca365af2110888cda59fcf5) | Reports a 0.395 peak and subsequent scores mostly around 0.35–0.37. Inspect feedback timing and the cost of overriding the actor. |
| [Experiment and release log](https://github.com/johnlikescarrot/generalist-gaming-agent/tree/cd17906f3dae6bac1aceb381e87e45622dbf1a74) | Reports three scores of 0.403, 0.369 and 0.321. The useful part is linking package identity to receipts. Different variants must stay separate. |
| [Seeded practice suite](https://github.com/Huzaifaaazhar/Generalist-Gaming-Agent/tree/92957aea71e233b9c79ddee5ab04a8e5638f50f3) | Describes 48 games and reports a 42-game short evaluation, 0.212 versus 0.199. Audit rights, scoring and independence before relying on this small gap. |
| [Klaus Gamer](https://github.com/Pavogani/klaus-gamer/tree/210fc0313cf7678f6dc928b535991e545aa4d9f2), [ReflexLab](https://github.com/pintu544/reflexlab-generalist/tree/45d49412cd0e92c4611a4fb5cf56700c7bbae7b6) and [control remapping](https://github.com/aDragon0707/gga-lab/tree/213296df653630c40be1529f0477274c5cde1209) | Six stand-ins, a synthetic arena and a changing-control test. Use the experimental ideas to test learning and recovery cheaply. |
| [Three-tier evaluation](https://github.com/LeowBrandon/Generalist-Gaming-Agent/tree/46f41906b3d3787634792dc11d18a150c732d2d2), [synthetic tests](https://github.com/Dan4Life/generalist-gaming-agent/tree/d246e118c47faf557a6445663b084546fd9d80e3) and [solver-free control](https://github.com/khangtruong-ui/generalist-gaming-agent/tree/498d4f9c5b290bb337c8e5281e8c3fa4c515535f) | Good examples of why a six-game mean, click-only accuracy and author-reported leaderboard numbers need separate labels. |

[Logical Arbitrage](https://garc.logarb.com/about.html) describes controllers edited by a model, a public [history dashboard](https://garc.logarb.com/leaderboard.html) and team-only experiments. It is a participant project, distinct from the official host despite the acronym. [Atlas coverage](https://atlas.lorm.ai/news/kaggle-gaming-agent-contest-teams-nearly-double-while-top-score-holds-at-0-588) is historical context. Use Kaggle for current scores.

### Other useful public notebooks

- [Clock and CPU starter](https://www.kaggle.com/code/vaibhavmahore/gga-20-hz-clock-latency-budget-and-cpu-starter), [time available](https://www.kaggle.com/code/dariushafshar/gga-game-clock-how-much-game-time-do-you-get), [action attribution](https://www.kaggle.com/code/kuantumknight/gga-which-action-moved-the-screen) and [trace inspection](https://www.kaggle.com/code/orel1986/gga-trace-referee-toolkit-notebook) for diagnostics.
- [Briefs and thinking cost](https://www.kaggle.com/code/haileycheng/gga-sample-games-briefs-and-the-cost-of-thinking), [visual anatomy](https://www.kaggle.com/code/monya1/gga-sample-games-visual-anatomy-crops-latency), [public agents illustrated](https://www.kaggle.com/code/asteriospanoras/gga-best-public-agents-explained-in-pictures) and [score decomposition](https://www.kaggle.com/code/chenshiyo/what-builds-0-38-sample-games-and-the-unseen-gap) for orientation.
- [Public stack synthesis](https://www.kaggle.com/code/b05204047elias/gga-guide-0-325-lb-56-nb-synthesis-live-lab), [failure notes](https://www.kaggle.com/code/alexchilton/gga-0-410-adaptive-coach-failure-notes), [decision ranking and bandits](https://www.kaggle.com/code/handeakn/2-layer-drex-agent-bandit-rl) and [solver-free control lead](https://www.kaggle.com/code/mforg74911/gga-qfn-control-emptied-solvers) for hypotheses. A claim in a notebook title is never a substitute for the score and version.

The [validation plan](validation.md) covers the practice sets and how to keep them independent.
