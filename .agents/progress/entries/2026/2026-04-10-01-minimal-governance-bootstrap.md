---
page_id: 20260410-01
date: 2026-04-10
title: 引入最小治理框架作为仓库基线
status: draft
related_commit_message: "chore(governance): bootstrap minimal governance stack"
related_commit_hash: ""
upstream_reference: ""
keywords:
  - governance
  - bootstrap
  - repo-setup
  - infinite-canvas
---
本次在当前“无限画布方案比拼”仓库中引入了最小可用版本的治理框架。

落地策略不是完整照搬上游治理仓，而是只保留必要能力：

- 引入 `vibe_governance/` 作为治理内核。
- 建立 `.agents/` 作为治理真源。
- 仅保留根目录 `AGENTS.md` 作为生成入口文件。
- 不启用 `copilot`、`cursor`、`claude`、`gemini`、`opencode` 等额外 adapter，避免在根目录和工具目录生成多余文件。

这次接入的核心目标是两点：

1. 让仓库具备可持续的规则沉淀与进展记录能力。
2. 保持当前业务仓的表面结构简洁，不让治理层喧宾夺主。

验证结果：

- 已执行 `python -m vibe_governance render --target .`
- 已执行 `python -m vibe_governance validate --target .`
- 当前最小治理栈可正常渲染并通过校验。

后续约束：

- 仓库级治理规则优先写入 `.agents/`，不要直接编辑生成文件。
- 若后续确实需要支持某个工具，再按需打开对应 adapter，而不是一次性生成全套适配层。