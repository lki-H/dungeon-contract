# Implementation and verification scope

Runtime: design 2.5, profile **dc_ruins.v8.p5.1**, battle protocol 8, control protocol **/ws V2**, tasks **dc_tasks.v5.p4.1**.

| Scope | Recorded result |
| --- | --- |
| Unity and packaging | The [November 9 review](review-20261109.md) recorded four focused client checks, 73 native and 23 compatibility groups, an ordinary Unity build, player controls, both role UIs and an offline LAN package audit. These checks follow the [November 7 repairs](review-20261107.md) and apply to the recorded build. |
| Backend and tooling | The [November 10 review](review-20261110.md) completed the isolated v8 MySQL/Redis suite with the race detector: six top-level tests and nine Worker subcases, with no failures or skips. Backend checks, both frontend builds and 80 source-tool tests are recorded in the dated reviews. |
| Browser | [November 10 browser verification](browser-validation.md) covered authentication, management views, room operations, reconnect and seven Control fixture checks. The [Web recording and screenshots](demo-walkthrough.md) identify the scenes they show. |
| Human playtest | The owner reported completing multiplayer, a full run and starting again after returning to the lobby on the latest package available at that time, without a major issue. Player and PC counts, network conditions and the package checksum were not recorded. |

The waived performance, full-flow and full-victory retests have no passing result. Existing evidence does not establish production throughput, public Internet operation, four-PC stability or finalized balance. The [testing guide](testing-and-evidence.md) covers reproducible checks and the [threat model](game-realtime-gm-demo-threat-model.md) explains deployment boundaries.

For the public Git revision, see [publication](publication.md) and [GitHub Actions](https://github.com/lki-H/dungeon-contract/actions/workflows/verify.yml). Earlier Unity and LAN results remain tied to their original builds.
