# Agent 使用说明（速记训练）

LLM agent 操作本 app 时优先用程序接口，不要靠截图猜：

- 页面加载后 `window.AppAgent` 可用（version 1）：
  - `AppAgent.stats()` → `{bank, page, lookups}`
  - `AppAgent.abbr("crossing")` → `{word, abbr}`（词库外 abbr 为 null）
  - `AppAgent.lookup("word 或中文")` → 切到查询页查简写（不记入记录）
  - `AppAgent.showPage("review"|"lookup"|"history"|"settings")`
- 键盘：Alt+1–4 切 tab，tab 栏左右方向键；所有按钮有文字或 aria-label。
- 接口永不返回令牌/key。设计/逻辑准则正本在
  https://github.com/alvas/word-review/blob/main/DESIGN_RULES.md
