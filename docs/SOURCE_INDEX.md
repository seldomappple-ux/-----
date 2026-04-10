# 上游来源索引

本文档用于统一记录外部项目来源、本地目录映射、快照状态与后续更新方式。

## 当前策略

- 引入方式：完整项目目录快照
- 落点目录：`sources/<project-slug>/upstream/`
- Git 策略：不使用 `submodule`，不保留各自 `.git/`
- 更新方式：手动快照

## 来源映射

| Project | Local Path | Upstream URL | Snapshot Status | Snapshot Date | Ref / Branch | Stack | Entry Points |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `tapnow-studio-pp` | `sources/tapnow-studio-pp/upstream/` | `https://github.com/chapterv/Tapnow-Studio-PP` | pending | TBD | TBD | TBD | TBD |
| `artflow` | `sources/artflow/upstream/` | `https://gitee.com/miaoooooooo/Artflow` | pending | TBD | TBD | TBD | TBD |
| `easyai` | `sources/easyai/upstream/` | `https://git.51easyai.com/wangbo/easyai` | pending | TBD | TBD | TBD | TBD |

## 快照维护流程

1. 在外部单独拉取或更新目标上游仓库。
2. 清空对应的 `sources/<project-slug>/upstream/`。
3. 重新复制最新快照内容，排除上游 `.git/`。
4. 回填本页中的快照日期、分支或 commit、技术栈和启动入口。
5. 再开始本轮比拼与测试。

## 目录约束

- `sources/<project-slug>/upstream/` 只表示某一时刻的上游快照。
- 不在 `upstream/` 中直接做本地实验性修改。
- 如果后续需要本地补丁或测试笔记，可增设 `sources/<project-slug>/local/` 或 `sources/<project-slug>/notes/`，本轮暂不创建。
