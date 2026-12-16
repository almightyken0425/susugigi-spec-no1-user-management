# 使用者管理規格指令

- 本 repo 是 Module Spec git。
- module id 是 `no1_user_management`。
- 本 module 目前僅有 Spec。
- 尚無 Design 與 Impl 對側。

## 規格政策

- 修改前使用 `product-scope`。
- 規格修改必須使用 `code-spec`。
- Markdown 必須使用 `doc-markdown`。
- Model 內容位於 `no1_data_models`。
- 新增 View 時套用 screen 政策。
- 新增 Logic 時套用 logic 政策。
- 不把實作細節寫入 Spec。

## 上游配對

- 需求根因由 Product git 仲裁。
- Product Map 對應 authentication。
- 進入實作前先更新產品註冊。
- 新增層必須遵守多層流程。

## 指令檔維護

- `AGENTS.md` 是規則單一真相。
- `CLAUDE.md` 僅保留相容入口。
- 不在相容入口複製規則。

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
