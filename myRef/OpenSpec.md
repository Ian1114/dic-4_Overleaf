# OpenSpec 精簡紀錄

本研究稿製作時使用 OpenSpec 管理 `dic4-overleaf-mcp` 變更。
原完整版本已使用 OpenSpec CLI 2.2.0 通過 strict validation。
這份副本只保留易讀摘要；完整 CLI 專案與原始證據仍在原 DIC4-conference/。

## Proposal

將 GarbageGo 提案改為英文 IEEE conference 草稿，使用 Overleaf MCP 完成檔案讀寫、檢查與 ZIP 匯出。

## Design

- 主檔組合六個章節，數值判斷與 LLM 解釋分工。
- 使用 MCP 1.30.0 相容於 overleaf-latex-mcp 1.0.1。
- 尚未取得的成效維持 Pending，不以資料量代替準確率。
- 本機驗證與雲端同步分開記錄。

## Requirements

1. 原始檔必須自足，所有 input 和 citation 都有對應。
2. IEEE 草稿為 4–8 頁，作者 Ian.Li。
3. MCP 必須有實際 stdio 操作，不只貼上 GitHub 網址。
4. ZIP 不得包含 Token、Cookie 或本機環境。

## Tasks

- [x] 整理摘要、六章與參考文獻。
- [x] 加入架構圖、流程圖、行號偽碼與評估設計。
- [x] 原版本完成 MCP：24 tools、61 次呼叫及越界拒絕驗證。
- [x] 原版本通過 OpenSpec strict validation。
- [x] 本副本整併圖表原始檔並更新 paper/ 路徑。

本副本未建立額外 openspec/、docs/、evidence/ 或 scripts/ 目錄。
