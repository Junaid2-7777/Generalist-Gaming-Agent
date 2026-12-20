# What decides first place

**Rules and competition pages checked 20 December 2026.** Start with the live [Overview](https://www.kaggle.com/competitions/generalist-gaming-agent/overview), [Data](https://www.kaggle.com/competitions/generalist-gaming-agent/data), [Rules](https://www.kaggle.com/competitions/generalist-gaming-agent/rules) and [host announcements](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion). These have priority over summaries. Kaggle's foundational terms take priority in a conflict with competition-specific terms. Confirm individual eligibility against the full terms.

## Contest at a glance

| Item | Verified position |
|---|---|
| Task | One offline agent plays unfamiliar real-time browser games. It sees screen images, a short goal and control brief, and protocol feedback. It acts by keyboard and mouse. |
| Host and sponsor | GARC (Generalist Agent Research Collective) hosts. The Trustees of Princeton University sponsor. Research code competition, ranking points and medals. |
| Games | 32 in 10 genres, nominally 10 minutes each. Four public practice titles. The other 28 are withheld. A [host response](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/768484) says the genre list stays undisclosed and audio is unnecessary. |
| Evaluation | Every submitted version is rerun over all games. Sixteen determine the public score, including all four practice titles. The other sixteen determine prizes. |
| Selection | Up to two final submissions. The better private **whole-submission** mean counts. The earlier submission wins an exact tie under the Rules. Select explicitly. |
| Environment | Kaggle Notebooks only. Internet off, CPU or GPU up to 9 hours. RTX Pro 6000 with 96 GB listed as available. Capacity and interactive quota can vary. |
| Limits | Five submissions per day per team, team size up to five. A single Kaggle account and one team per person. |
| Awards | USD 50,000 total. Places 1 through 5 receive $16,000, $12,000, $9,000, $7,000 and $6,000. Team prizes normally split evenly among eligible members unless all agree and notify Kaggle before payment. |

### Deadlines

| Event | UTC | India time |
|---|---|---|
| Competition opened | 23 Nov 2026 | Opening date listed in UTC |
| Accept rules and enter | 22 Feb 2027, 23:59 | 23 Feb, 05:29 IST |
| Complete team mergers | 22 Feb 2027, 23:59 | 23 Feb, 05:29 IST |
| Final submission | 1 Mar 2027, 23:59 | 2 Mar, 05:29 IST |

The host may revise these dates. [Timeline](https://www.kaggle.com/competitions/generalist-gaming-agent/overview/timeline) and [prizes](https://www.kaggle.com/competitions/generalist-gaming-agent/overview/prizes). Finish any merger early. Check the combined submission count against the allowance of one team **at the time of request**, membership and acceptance by every member. The general rules apply the request-date test even though the competition-specific wording also discusses the merger deadline.

## Score mechanics

For a higher-is-better game, the [Data description](https://www.kaggle.com/competitions/generalist-gaming-agent/data) specifies

```text
game score = clip((raw progress − idle floor) / (human reference − idle floor), 0, 1)
P = (4 × S + 12 × H) / 16 = 0.25 × S + 0.75 × H
Q = sum(private game scores) / 16
final team score = max(Q of selected run A, Q of selected run B)  when two are selected
```

Here S is the mean on the four samples during that scored run. H is its mean on the other twelve public games. Q is a different set of games. The agent receives no official score channel. The [shipped implementation](https://www.kaggle.com/competitions/generalist-gaming-agent/data) in `gga/game.py` (`get_score` and `_merge`) uses the best validated reading through the deadline. The reader defines the underlying progress, which can itself accumulate, reset, or reward a single battle. A death may cost time and destroy future opportunity even where the prior best survives. `gga/scoring.py` also supports a lower-is-better ratio of reference to positive value, clipped, with zero for a nonpositive value. Its existence gives no evidence about hidden titles. The exact human calibration procedure remains [unanswered in the reviewed thread](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/765384).

The [research site](https://generalistgaming.org/) illustrates session memory and game selection. Its [published results](https://generalistgaming.org/data/results.json) describe a 32-game mean on a separate reference scale. Use the competition instructions for scoring. See [the comparison](research.md) before interpreting its human score.

### What the public board can tell us

A single game moved from zero to the cap adds 0.0625 on its own board. Four perfect samples can contribute 0.25 public and zero private directly. One extra tenth on **each** of the other twelve public games adds 0.075 public. One extra tenth on **each** private game adds 0.100 private.

Given only P, H lies between `max(0, (4P − 1)/3)` and `min(1, 4P/3)`. The table treats displayed scores as exact for illustration. Three-decimal display adds rounding uncertainty.

| Public P | Minimum possible H, S = 1 when feasible | H if S = 0.8 | Maximum possible H |
|---:|---:|---:|---:|
| 0.352 | 0.136 | 0.203 | 0.469 |
| 0.400 | 0.200 | 0.267 | 0.533 |
| 0.429 | 0.239 | 0.305 | 0.572 |
| 0.490 | 0.320 | 0.387 | 0.653 |
| 0.534 | 0.379 | 0.445 | 0.712 |
| 0.588 | 0.451 | 0.517 | 0.784 |

The difference between 0.588 and 0.429 equals **2.544 capped game points** across sixteen. At equal S it would require +0.212 in H. The two H intervals overlap. Their relative hidden performance, policies and private ranks cannot be deduced from those totals. A solver-free agent can also score on the samples. Subtracting 0.25 from every score would often understate its performance.

For private planning, 0.50, 0.60 and 0.70 require sums of 8, 9.6 and 11.2. With six zeros the ceiling is 0.625. A concrete 0.60 scenario is four games at 1, six at 0.70, four at 0.35 and two at 0. The strategic question is how many zero and low-scoring games we can rescue without losing strong games. The scenarios illustrate coverage requirements. The winning score is unknown.

## Leaderboard snapshot

[Public leaderboard](https://www.kaggle.com/competitions/generalist-gaming-agent/leaderboard) and [overview](https://www.kaggle.com/competitions/generalist-gaming-agent/overview), around 09:55–10:00 UTC on 20 Dec 2026. The UI showed 10,427 entrants, 3,360 participants, 3,163 teams and 34,065 submissions. These counts change independently. Entries below are the displayed team counts.

| Rank | Team | Public | Entries |
|---:|---|---:|---:|
| 1 | Daniel Franzen | 0.588 | 51 |
| 2 | Naoism | 0.534 | 33 |
| 3 | Majkel | 0.505 | 12 |
| 4 | Elias T.-H. Shieh | 0.494 | 34 |
| 5 | Android | 0.490 | 40 |
| 6 | Zero | 0.478 | 74 |
| 7 | evil Beagle | 0.478 | 62 |
| 8 | Keith Tyser | 0.477 | 53 |
| 9 | Jessard | 0.471 | 59 |
| 10 | hwlee | 0.468 | 42 |
| 20 | UniQ Qin | 0.445 | 19 |
| 30 | AA | 0.438 | 23 |
| 40 | maniginam | 0.433 | 27 |
| 49 | HirokiNagao | 0.430 | 23 |

The best [publicly listed notebook](https://www.kaggle.com/competitions/generalist-gaming-agent/code?competitionId=165501&sortBy=scoreDescending&excludeNonAccessedDatasources=true) I found scored 0.429. Even the 49th visible team exceeded that. A public model, dataset or forum post associated with a leading participant does not reveal the system that produced their team score. See [public work](public-work.md) for what can actually be inspected.

## Prize eligibility checklist

Use [Rules sections B and C](https://www.kaggle.com/competitions/generalist-gaming-agent/rules) for the exact terms. Record compliance evidence privately throughout development.

- **Entry and identity.** Verify registration, age of majority or applicable consent, residency, sanctions, local eligibility, employer rights and any sponsor/Kaggle affiliations. Staff say [unresolved identity verification](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/769848) can block entry and awards. A visible Submit button is insufficient proof. [Verification support](https://www.kaggle.com/contact#/account/verify).
- **Data.** The license shown is MIT. Section B also requires protecting competition data from nonparticipants, reporting potential unauthorized access and cooperating with remediation. Keep the dataset, harness copies, frames, screenshots, game files, logs derived from competition content and any protected artifacts out of this public repository. Reference the original mount and file names.
- **Collaboration.** No private sharing of competition code or data outside the team. The [pinned staff guide](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/760722) directs public code sharing through Kaggle forums or notebooks. Any future competition implementation should stay in team-controlled storage unless released through the authorized public route. Keep this public planning record free of entry code. The [official Discord](https://discord.gg/kaggle) is a public conversation space. Staff direct important questions to the forum.
- **Originality.** No human predictions or hand labeling of validation/test records. Use only the declared observation and action interface. Do not try to identify hidden titles from evaluation order, inspect game internals, extract hidden data, manipulate scoring or communicate externally. Keep attribution and a record of original contributions. [Kaggle staff](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/763335) explicitly warn that trivial copies are ineligible for prizes.
- **External resources.** Overview permits freely available public data and pretrained weights. B.6 also describes a host-assessed reasonableness standard for access and cost. Default to no-cost, publicly obtainable, documented resources. Check source, revision, availability in all relevant regions, terms and reproduction rights before use. Do not assume private recordings qualify. [Open question](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/764117).
- **Development tools.** [Kaggle staff](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/761341) allow appropriately licensed automated ML tools subject to the rules. The follow-up about uploading logs and screenshots was separate. Tool permission does not settle permission to transfer competition data. Offline inference remains mandatory.
- **Winner license.** Prepare original work for MIT release. Preserve distinct third-party terms and notices. [Staff on Apache code and infrastructure](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/763335) distinguish unmodified standard engines from copied notebook code. They say separate credited Apache components are generally acceptable subject to sponsor use and reproduction. [Unlicensed notebooks](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/768887) confer no automatic MIT rights. The MIT grant has exceptions for some inputs and pretrained models. Those exceptions do not grant rights missing from the upstream license.
- **Unresolved cases.** Check [quantized weights and drafters](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/767388), [Qwen3.8](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/770253), [NitroGen](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/765399) and [sample-specific scripts](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/762534) for new host rulings. Our default is an original, identity-blind policy and a readily licensable backbone. [Staff announced slower holiday responses](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/769872).
- **If selected.** Respond to first notification within one week and return required documents within two weeks of the applicable notice. Prepare eligibility, licensing, release and tax forms as requested. Deliver exact training and inference sources, dependency and hardware details, all parameters, preprocessing, data lineage, instructions, required third-party software and enough documentation to reproduce the result. Keep sensitive forms and personal information outside Git. The Rules describe California law and Santa Clara County jurisdiction.

The [campaign checklist](campaign.md) turns these conditions into decisions before a run, before final selection and after notice.
