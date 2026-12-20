# Source register and refresh method

Snapshot taken on **20 December 2026 UTC**. The tables contain public references and observations. Do not use them as model features. Keep the existing snapshot when refreshing so changes in scores, URLs and best versions can be audited.

## How the register was built

| Register | Scope and interpretation |
|---|---|
| [notebooks.csv](notebooks.csv) | From the signed-in [competition Code view](https://www.kaggle.com/competitions/generalist-gaming-agent/code?competitionId=165501&sortBy=scoreDescending&excludeNonAccessedDatasources=true) sorted by public score. Reached 508 unique notebook links, including pinned results. Retained all 223 with a displayed numeric score. The 285 without a score include writeups and tools. Selected examples are linked in [research](../research.md). |
| [discussions.csv](discussions.csv) | Indexed all four [forum pages](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion?sort=recent-comments) and checked 61 topics and visible replies. Topic titles and notes are paraphrases. Staff and host labels indicate a response or post carrying that badge. Other rows are questions, reading leads, participant reports or discussion. The reading notes are our interpretation. |
| [repositories.csv](repositories.csv) | Public GitHub name search plus a search for the exact phrase “generalist gaming agent” and Kaggle in repository name, description and README, created from 1 November 2026 onward. The latter returned 81 candidates. Selected 52 project leads after screening names and README material. A commit URL preserves the inspected point in time. All 52 commit IDs resolved on GitHub at review time. Inclusion confers no permission to reuse code. |

The search also covered the organizers' project, arXiv, model cards, benchmark sites, independent writeups, public dashboards and related datasets. Direct citations sit beside the claims in the guides. Searches for leading teams did not establish a public reproducible entry matching first place. Coverage excludes private solutions, unpublished notebooks, deleted material, closed chats and content outside the visible filters. Unverified leaderboard claims on other sites stay labeled as reports.

## Reading the notebook table

- `listing` distinguishes the two pinned starters. The remaining rows follow directory order, including ties. A row is one notebook slug. Neither its row position nor its score gives a team's rank.
- `public_best` is the displayed best score normalized to three decimals. `best_version` comes from the notebook's best-score label where inspected.
- `viewed_version` is the version opened for the detailed check. It can differ from the latest and from the best. `viewed_public_score` is blank when that field was absent or the individual page was not checked. No blanks were imputed as zero.
- `url` generally follows a live notebook slug. The leading V21 has a verified script-version link. If a link changes, find the owner, use the version picker and record the exact ID and inputs before reproducing anything.
- The score/slug sequence was cross-checked against the browser capture. Counts and rounded scores describe a listing, with substantial shared ancestry and multiple trials per notebook.

## Rechecking the analysis

1. Reopen [Overview](https://www.kaggle.com/competitions/generalist-gaming-agent/overview), [Rules](https://www.kaggle.com/competitions/generalist-gaming-agent/rules), [Data](https://www.kaggle.com/competitions/generalist-gaming-agent/data), [Leaderboard](https://www.kaggle.com/competitions/generalist-gaming-agent/leaderboard) and [Models](https://www.kaggle.com/competitions/generalist-gaming-agent/models). Record UTC and any changes to limits, deadlines, the split, software versions or model availability. The Kaggle UI is authoritative for competition state.
2. Check [staff rulings on reuse](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/763335), [weights](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/770253), [derivatives](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/767388), [scripted samples](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/762534) and [recordings](https://www.kaggle.com/competitions/generalist-gaming-agent/discussion/764117). Use the speaker badge, date and actual answer. A question about a rule does not create one.
3. Sort Code by public score again, note visible filters and collect until the list ends. Check pinned rows separately, deduplicate by slug, flag missing scores, then recheck versions manually for the high-value entries. Review recent discussions and forks separately for new evidence.
4. For the [57-run analysis](../public-work.md), open V26 of the [source notebook](https://www.kaggle.com/code/goodpjw2008/gga-17-versions-no-clear-gain-lb-0-414). Take only raw scores in its 17 experiment rows. Exclude the printed means. The group sizes in display order are 23, 1, 9, 3, 3, 3, 1, 1, 1, 2, 1, 1, 1, 3, 1, 2 and 1. Use sample SD with denominator n−1. For the permutation calculation keep group sizes fixed and reuse the shuffled vector for each Fisher–Yates pass. The recorded calculation started from seed 20261220, updated a 32-bit unsigned state by multiplying by 1664525 and adding 1013904223 modulo 2³², and divided by 2³² for each draw. Compare the between-group statistic including ties. These calculations check the reported table, with no claim of independent model reproduction.
5. Refresh only model-level statistics from the organizers' [research results](https://generalistgaming.org/data/results.json). Validate date, placeholder status, scale, settings and game count first. The separate human figure and the competition's scale are discussed in [research](../research.md).
6. For an external repository, compare the pinned commit and new head. Verify each component's license, origin, claims and reproducibility independently. `NOASSERTION` and `unidentified` require manual inspection. Preserve attribution for all material considered.

Revisit the register weekly during implementation, after any announcement and before freezing entries. The public repository contains no Kaggle dataset copies, third-party notebooks, participant-only code, images, personal account records or hidden-game traces.
