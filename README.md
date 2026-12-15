# 墨匣 (Moxia) · 全能写作 · 导图 · 参考书架工作台 (Android v141)

## v141 核心修复
1. **修复漫画模块大「＋ 收录漫画」卡片点击无反应**：修正误写的 `#hiddenComicInput` 为真实文件选择器 `#hiddenComicImport`，点击立即拉起系统文件选择器导入 `.cbz / .zip / PDF / 多图`。
2. **修复人设图鉴点击外部空白无法收起档案卡**：修正 `getElementById('charStageWrap')` 为 `querySelector('.char-stage-wrap')`。
3. **新增门禁第 15 项（全量 `.click()` 目标 DOM ID 实存校验）**：确保全库所有文件导入、隐藏按钮触发 100% 指向真实存在的 DOM 节点。
