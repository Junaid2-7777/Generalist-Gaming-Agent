# Generalist Gaming Agent

**Goal — win the final private leaderboard.** Research snapshot, 20 December 2026. This directory contains a plan and a source register. No agent has been built, benchmarked or submitted by this project in this phase.

## The decision

Build one agent that learns the controls and recognizes progress from the screen while it plays. Start with a model that can issue short, timed inputs. Test whether a fast visual controller that checks the latest frame can beat that baseline on **unfamiliar games**. Keep model, game set and real-time budget fixed for this comparison.

Why start there?

- [Kaggle scores](https://www.kaggle.com/competitions/generalist-gaming-agent/data) four familiar games and twelve hidden games publicly. The final sixteen are all hidden. Perfect play on the four samples can add **0.250 public** with no direct effect on final rank.
- The [public leader](https://www.kaggle.com/competitions/generalist-gaming-agent/leaderboard) was at **0.588**. The highest [scored notebook I could inspect](https://www.kaggle.com/code/ozertuu/gga-agent-0-429?scriptVersionId=378721190) was **0.429**. The gap is 2.544 full-game points across sixteen. There is no verified private winning threshold.
- [One public ablation](https://www.kaggle.com/code/mansiaggarwal88/gga-ablation-solvers-are-half-the-public-score) fell from a 0.3515 baseline average to 0.169 on a run without sample specialists. [Another study](https://www.kaggle.com/code/goodpjw2008/gga-17-versions-no-clear-gain-lb-0-414) reported 57 runs with no clear gain between 17 variants. The best run of its most repeated variant beat its mean by 0.0464.
- At 20 frames per second, the agent gets at most five fresh decisions a second. Missing a decision point delays the input by another 200 ms. A planner must be able to revise its advice while a simpler policy keeps acting.

**The first engineering milestone** is a trace that aligns each accepted input with the frames it could have affected, followed by a paired comparison on independent games. The [first three days](campaign.md#first-three-working-days) and [comparison design](agent.md#the-decisive-experiment) specify the sequence. Training and scoring runs come later.

## Reading guide

| If you need to… | Open |
|---|---|
| Check the split, prize conditions, eligibility, standings and score bounds | [Competition and rules](competition.md) |
| Build against the actual API, avoid timing errors and package an offline notebook | [Harness and action contract](harness.md) |
| Understand leading shared entries, ablations, copy variance and best-of-many bias | [Public work](public-work.md) |
| Select papers, model weights, serving options and independent implementations | [Research and model choices](research.md) |
| Design online adaptation, motion tracking, planner control and recovery | [Proposed agent](agent.md) |
| Test on unseen games, qualify readers and choose two complete entries | [Validation protocol](validation.md) |
| Allocate compute, decide which experiments to run and prepare the final entry | [Dated campaign and experiment backlog](campaign.md) |
| Audit coverage or refresh the research | [Source register and methods](evidence/README.md) |

### Searchable evidence

| File | Coverage in this snapshot |
|---|---|
| [notebooks.csv](evidence/notebooks.csv) | 223 scored public notebook links across 94 owners. Both starters and the first 20 unpinned results have version checks. |
| [discussions.csv](evidence/discussions.csv) | 61 forum topics with source type, topic summary, operational implication and direct link. |
| [repositories.csv](evidence/repositories.csv) | 52 external GitHub leads with commit-specific links and repository license hints. |

## Deadlines and boundaries

[Entry and merger](https://www.kaggle.com/competitions/generalist-gaming-agent/overview/timeline) close **22 February 2027 at 23:59 UTC**. Final submission closes **1 March 2027 at 23:59 UTC**. In India these are 05:29 on 23 February and 2 March respectively. Target final runs by 27 February. Recheck the live dates and [Rules](https://www.kaggle.com/competitions/generalist-gaming-agent/rules) before acting.

This repository is public. Keep competition data, private traces, credentials and future entry code in appropriate team-controlled storage. Follow the [staff sharing guidance](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/760722) for any public release of competition code. The repository license covers our own material. Linked assets and third-party work retain their own terms.
