# 上游项目承载目录说明

这个目录用于承载参与比拼的外部项目完整快照。

统一规则：

- 每个项目使用 `sources/<project-slug>/` 独立承载。
- 上游原始快照统一放在 `sources/<project-slug>/upstream/`。
- 不在 `upstream/` 里直接做实验性修改。
- 如果以后需要本地补丁、适配脚本或测试笔记，再在对应项目目录下补 `local/` 或 `notes/`。

当前规划中的项目包括：

- `tapnow-studio-pp`
- `artflow`
- `easyai`
