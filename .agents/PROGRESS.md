<!--
managed-by: vibe-governance 1.2.1
upstream-repo: https://github.com/example/vibe-governance
upstream-version: 1.2.1
upstream-published-at: 2026-04-01T00:00:00Z
checksum-sha256: d9c857c397072eb509c5d63e257a6239b920de8225e38ebbb2b83f33015414eb
managed-note-en: DO NOT EDIT DIRECTLY. Regenerate with `vibe-governance render`.
managed-note-zh: 请勿直接编辑此文件, 请运行 `vibe-governance render` 重新生成.
-->
# PROGRESS

## Project Version

- Current project version: `0.1.0`

## Purpose

Use this file as a sliding index, not a long-form journal. Detailed history lives under `.agents/progress/entries/` and `.agents/progress/archived/`.

## Active Architecture Decisions

| ID | Status | Title | Summary |
| --- | --- | --- | --- |
| `ADR-0001` | `active` | Minimal governance footprint | Only the governance engine, .agents source tree, and the root AGENTS.md entrypoint are kept by default. |
| `ADR-0002` | `active` | Comparison-first repository structure | Governance exists to support evaluating infinite canvas solutions, not to dominate the repository layout. |
| `ADR-0003` | `active` | Adapter outputs stay opt-in | Additional adapter files are disabled unless the repo later chooses to support a specific tool explicitly. |

## Active Entries

| Page ID | Date | Title | Status | Path | Related Commit Message |
| --- | --- | --- | --- | --- | --- |
| `20260410-01` | `2026-04-10` | 引入最小治理框架作为仓库基线 | `draft` | `.agents/progress/entries/2026/2026-04-10-01-minimal-governance-bootstrap.md` | chore(governance): bootstrap minimal governance stack |

## Archive

- Active entries older than the latest 10 should remain in `.agents/progress/entries/` and be located by search or tooling.
- Entries that have already been promoted upstream belong in `.agents/progress/archived/`.
- Upstream promotion must go through human-reviewed pull requests.
