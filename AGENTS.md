# AGENTS

<!-- PROJECT-MEMO:START -->
## 项目上下文协议（Project Memo）

本项目启用了 `project-memo`（项目备忘）机制，所有跨会话记忆以纯 Markdown 保存在 `_context/` 目录中。

1. **新对话开场**：优先阅读 `_context/BRIEF.md`（或运行 `python3 ~/.agents/skills/project-memo/scripts/memo.py brief`），同时关注是否有文档被用户手动修改或新增未登记文件；用 2~3 句话向用户确认当前状态后再继续工作。
2. **按需深挖**：了解背景与术语看 `_context/CONTEXT.md`，查文件位置看 `_context/ARTIFACTS.md`，查历史结论及已排除方案看 `_context/decisions/`，查未决/二期项看 `_context/QUESTIONS.md`。
3. **书记官纪律（严禁静默覆盖）**：
   - 讨论中一旦出现明确拍板、推翻旧决策、排除备选方案、界定核心边界或产生关键待决问题时，可在回复末尾附一行极简提醒，但**不要擅自修改 `_context/` 文件**。
   - 仅在用户主动要求（如“整理上下文”“同步记忆”“记一下结论”）时，整理增量变更单（含用户手改文档的 Diff）供用户确认，确认后再写入并刷新简报与快照。
   - 若用户手动修改了标注为 `canonical` 的权威文档，且与历史记录冲突，以用户最新手改文档为准并主动提醒同步。
4. **详细规范**：触发 `project-memo` Skill 并优先调用其内置脚本 `memo.py`。
<!-- PROJECT-MEMO:END -->
