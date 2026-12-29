<a href="https://scubalabs.pages.dev/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/scubalabs/.github/main/profile/mission.png"><img src="https://raw.githubusercontent.com/scubalabs/.github/main/profile/mission.gif" width="1280" alt="Scuba Labs. Independent research in AI and software security."></picture></a>

Scuba Labs is an independent lab working on AI and software security. We train models, study how they make decisions and analyze software vulnerabilities.

[Source repositories](https://github.com/scubamount?tab=repositories) · [MLX models](https://huggingface.co/SCUBALABS) · [Lab website](https://scubalabs.pages.dev/) · [Contact](https://scubalabs.pages.dev/#contact)

## Which answers need a second look?

We asked LFM3-1.7B whether a source supported a claim. It got **62 of 200 wrong**. With [Scuba Decide](https://github.com/scubamount/scuba-decide#models), it returned **136 answers, 8 wrong**, and sent **64 for review**.

[![The same 200 claims in the same order. Answering all: 138 correct, 62 wrong. With Scuba Decide: 128 correct, 8 wrong and 64 deferred.](./claim-checks.png)](https://scubalabs.pages.dev/research/answer-or-review/#recount)

We set the review cutoffs on 300 separate examples. Each mark above represents one test pair from SNLI. A confident mistake can still pass.

[Inspect individual claims](https://scubalabs.pages.dev/research/answer-or-review/#examples) · [Saved answers](https://scubalabs.pages.dev/research/answer-or-review/v1/decide.json) · [Data, attribution and commands](https://github.com/scubamount/scuba-decide/blob/46e2843dcfacd8e4c41a98c5adc56aca388ecde0/examples/README.md)

## What reaches the model?

We pointed Claude Code at a local test server. With the module active, [Scuba Filter](https://github.com/scubamount/scuba-filter) 0.1.3 kept our fake GitHub token out of the requests and saved conversations in all 13 tests. Split or encoded keys can still get through. [See what we tested](https://github.com/scubamount/scuba-filter/blob/43cede617e1ef8415b07eda239cc23a1b0c5f5e6/README.md#what-claude-reads).

## Find a repository

| If you want to… | Start here |
|:--|:--|
| Give a model a desktop | [Scubadive](https://github.com/scubamount/scubadive) lets it see your screen and use your mouse and keyboard. [Watch the demo](https://scubamount.github.io/scubadive/) |
| Reset a Linux guest | [Scuba OS](https://github.com/scubamount/scuba-os) restores memory and disk from a snapshot. Changes outside the guest remain. [Guide](https://scubaos.pages.dev/) |
| Resume a coding session | [Agent Inflight](https://github.com/scubamount/agent-inflight) keeps unfinished work in one local file. [Guide](https://scubamount.github.io/agent-inflight/) |
| Check a proposed fix | [Scuba Replay](https://github.com/scubamount/scuba-replay) records whether a second agent saw the same test fail before the fix and pass afterward. |
| Check a report | [Scuba Research](https://github.com/scubamount/scuba-research) saves sources and flags repeated results or search limits. [Scuba Cite](https://github.com/scubamount/scuba-cite) flags names and numbers to check in context. |

<details>
<summary>Model hosting, voice and graphics tools</summary>

- [Model Mesh](https://github.com/scubamount/model-mesh) routes requests through one local address. An alias can try another model, but every attempt can fail.
- [Scuba Tank](https://github.com/scubamount/scuba-tank) serves a local GGUF model. In auto mode it can unload the model when it detects a game.
- [Scuba Talk](https://github.com/scubamount/scuba-talk) gives an agent a consistent speaking voice on your Mac.
- [DLSS Version Toolkit](https://github.com/scubamount/dlss-version-toolkit) updates DLSS files on Windows and requests per-game presets. The driver can reject a change.
- [Graphics Card](https://github.com/scubamount/graphics-card) lets you take a GPU apart in your browser and simulate how it heats up.

</details>

### Models and upstream work

Our [MLX conversions and quantizations](https://huggingface.co/SCUBALABS) use weights from [Apodex](https://huggingface.co/apodex/Apodex-1.0-4B-SFT), [WeiboAI](https://huggingface.co/WeiboAI/VibeThinker-3B), [Ornith AI](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) and [Nanbeige](https://huggingface.co/Nanbeige/Nanbeige4.2-3B). These are separate from the claim check above.

Merged pull requests by [scubamount](https://github.com/scubamount): [oMLX](https://github.com/jundot/omlx/pulls?q=is%3Apr+is%3Amerged+author%3Ascubamount) · [Mercury](https://github.com/itsflownium/mercury-hermes-rust-rewrite/pulls?q=is%3Apr+is%3Amerged+author%3Ascubamount) · [Herm](https://github.com/liftaris/herm/pulls?q=is%3Apr+is%3Amerged+author%3Ascubamount) · [CodeBoarding](https://github.com/CodeBoarding/CodeBoarding/pulls?q=is%3Apr+is%3Amerged+author%3Ascubamount) · [GlazeWM](https://github.com/glzr-io/glazewm/pulls?q=is%3Apr+is%3Amerged+author%3Ascubamount)
