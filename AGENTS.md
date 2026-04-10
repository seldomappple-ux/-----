<!--
managed-by: vibe-governance 1.2.1
upstream-repo: https://github.com/example/vibe-governance
upstream-version: 1.2.1
upstream-published-at: 2026-04-01T00:00:00Z
checksum-sha256: e9ac2b1e96d4fa7806539bf0a05304f46a690fec10d7b13320db6cff6ed4a084
managed-note-en: DO NOT EDIT DIRECTLY. Regenerate with `vibe-governance render`.
managed-note-zh: 请勿直接编辑此文件, 请运行 `vibe-governance render` 重新生成.
-->
# AGENTS / 代理总则

This repository uses a deterministic governance stack. Keep this file short and treat `.agents/` as the source of truth.

## Profile / 配置

- `project_type`: `governance`
- `project_version`: `0.1.0`
- `project_lang`: `zh`
- `comment_lang`: `zh`
- `doc_mode`: `zh`
- `agent_adapters`: ``
- `upstream.repo`: `https://github.com/example/vibe-governance`
- `upstream.version`: `1.2.1`
- `upstream.sync_strategy`: `manual`
- `mcp.enabled`: `False`

## Source Of Truth / 规范真源

- `.agents/profile.yaml`
- `.agents/RULES.md`
- `.agents/overrides/rules.yaml`
- `.agents/architecture-decisions.yaml`
- `.agents/progress/entries/`

## Core Rules / 核心规则

### `governance.entrypoint`
Root AGENTS.md is the stable human entrypoint. Treat .agents/ as the canonical source tree for profile, local rules, structured overrides, and progress records.

### `governance.managed_outputs`
Do not edit generated adapter files directly. Apply durable changes in .agents/profile.yaml, .agents/overrides/rules.yaml, or canonical upstream templates, then rerender.

### `governance.onboarding_sequence`
When taking over the repository, read README.md, docs/SOURCE_MATERIALS.md, ARCHITECTURE.md, and .agents/PROGRESS.md before relying on generated adapter files. Align on local context first, then act.

### `git.flow`
Use a Git Flow style branch strategy with at least main and dev. Feature and release work should branch from dev unless a project-specific workflow overlay says otherwise.

### `git.conventional_commits`
Commit messages must follow Angular or Conventional Commit format. Progress entries must always record Related Commit Message and should also record Related Commit Hash.

### `comments.language`
Code comments must follow the configured comment language in profile.yaml. Use English comments for English projects, and use Chinese comments with half-width punctuation for Chinese projects.

### `code.architecture`
Prefer high cohesion, low coupling, clear module boundaries, and concise Doxygen-style API comments when the language or framework supports them.

### `docs.split`
User documentation and developer documentation must remain separate. The root documentation should link to quick start, deployment, and developer-facing references instead of mixing all detail into one file.

### `docs.directory_readme`
Every stable manually maintained directory must include a Chinese Markdown explainer file, preferably `README_中文.md`. A Chinese `README.md` also counts if it already explains the directory's purpose. Skip VCS internals, caches, and generated transient directories.

### `progress.lifecycle`
Progress entries must move through draft, promotable, and upstreamed states. PROGRESS.md is a sliding index, not a full transcript. Archive older or upstreamed entries instead of expanding the index forever.

## Generated Outputs / 生成输出

- `.github/copilot-instructions.md` when `copilot` is enabled / 启用 `copilot` 时生成
- `.github/instructions/project-governance.instructions.md` when `copilot` is enabled / 启用 `copilot` 时生成
- `.cursor/rules/governance.mdc` when `cursor` is enabled / 启用 `cursor` 时生成
- `CLAUDE.md` when `claude` is enabled / 启用 `claude` 时生成
- `GEMINI.md` when `gemini` is enabled / 启用 `gemini` 时生成
- `.opencode/AGENTS.md` when `opencode` is enabled / 启用 `opencode` 时生成
- `.agents/PROGRESS.md` on every render / 每次渲染都会更新
