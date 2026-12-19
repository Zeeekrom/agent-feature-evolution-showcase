# T2.1 · Agent Feature Evolution

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**How coding-agent features mature, one capability at a time, with an official source for every step**. **Research**: no finished records yet.

| | |
|---|---|
| **Problem** | A coding-agent feature is rarely complete when it ships, but official changelogs are written by release, so one feature's story is scattered across dozens of versions and rarely says how it worked before or why it changed. |
| **What I built** | A plan and a record format that follows one capability at a time across the tools: how it worked before, how it works now, which version changed it, and why, each step linked to an official source. So far, 3 sample entries for one capability; no capability page is finished. |
| **Key choice** | Record by capability, not by release the way changelogs and trackers do. Only first-hand sources (official changelog, documentation, release record) count as evidence, and each "why" is marked as the vendor's own words or my inference. I chose not to build on an existing tracker. |
| **Results** | No finished results yet: 0 capability pages as of 14 December. The 3 sample entries all cover one capability (Claude Code's undo), and each was checked against the official changelog. |
| **My part, AI's part** | Claude Code surveyed existing work and drafted the plan and the sample entries. I set the question, the scope and the sourcing rules, and accept or reject every change. |
| **What went wrong, and limits** | An existing tracker I checked dated one feature's first appearance about 9 months late, so second-hand sources only point me to where to look and everything is checked against the official text. Limits: a "why" is often only an inference, and this records changes; it does not test or rank the tools. |
| **Tools** | Claude Code · official changelogs · npm and GitHub release dates |

> [!IMPORTANT]
> **Invite-only reading room: the full write-up of this project.** Design notes, diagrams, data and selected code that this page leaves out. First time here? Request access first: sign-in codes go only to approved emails.
>
> [![Request access](https://img.shields.io/badge/Request%20access-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already approved? Sign in →](https://img.shields.io/badge/Already%20approved%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t2-1/)

## The idea

Email once had only a Send button; now you can unsend. Coding agents (AI assistants that read code, edit files and run commands on their own, such as Claude Code, Codex, Cursor or OpenCode) are the same: many features were not complete when they first shipped. Undoing an agent's edits, for example, once meant rolling back with git yourself; some agents now take back both the code and the conversation in one step.

Official changelogs are written by version: what this release added, what it fixed. One feature's story is spread over dozens of releases, and they rarely say how it worked before or why it changed.

T2.1 turns this around and records by capability: pick one capability, look across the tools, and answer four questions. How did it work before? How does it work now? Which version changed it? Why? Every step links to an official source.

It serves its parent project, [T2 · Building a Coding Agent](https://github.com/Zeeekrom/coding-agents-showcase), which rebuilds coding-agent features one at a time on an open-source base: seeing how a feature matured in existing tools helps decide what to rebuild first.

Before starting, existing work was checked (11 December 2026): official changelogs and existing trackers are organised by release, or by which tool shipped a feature first. None follows one feature as it was completed step by step inside a tool.

## Limits

- **Only first-hand sources count as evidence.** Each step needs at least one: an official changelog, official documentation or a release record. Second-hand trackers and blog posts only point to where to look.
- **"Why" is often an inference.** Vendors rarely explain a change, and for closed-source tools the reason can mostly only be inferred. Each step says whether its reason comes from the vendor or is inferred.
- **Records, not a benchmark.** It traces how features changed from what vendors have published; it does not test or rank the tools.
- **Short quotes, then a link.** Changelog text is summarised in my own words, with at most a short quote; the originals stay at the source.

## Status

Started on 11 December 2026 as a sub-project of T2; the name is a working name. A first-round plan is written and waiting on my decisions, so there is no large-scale collecting yet. As of 14 December 2026, three sample entries for one capability have been written to try out the format, each checked against the official changelog, and no capability page is finished. Next, in broad terms: settle the plan, write the first capability pages, then suggest to T2 which feature to rebuild first. No code is published here; the output of this project is records, not a program. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

The survey of existing work and the sample entries are available on request, and if a feature in a coding agent you use has changed in a way worth recording, I would like to hear about it: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 14 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Agent Feature Evolution. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
