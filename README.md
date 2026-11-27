# GarbageGo — DIC4

作者：Ian.Li · chad11141114@gmail.com

參考 [同組同學的架構](https://github.com/hobartXIII/ICEIB2027)，保留論文、必要素材與操作說明。

```text
DIC4-conference-simple/
├── myRef/          # 原提案、A2Z、資訊圖及 OpenSpec 摘要
├── paper/          # LaTeX 原始檔、參考文獻及預覽 PDF
├── .gitignore
└── README.md
```

## 論文與 Overleaf

paper/main.tex 組合摘要、Introduction、Related Work、Proposed Scheme、Experiments、Conclusion。
架構圖、流程圖與偽碼已併入對應章節，參考文獻為 references.bib。
預覽檔為 paper/GarbageGo_IEEE.pdf，已重新編譯確認為 7 頁。研究成效尚未完成，結果表保留 Pending。

將 paper/ 內的 .tex、.bib 檔壓成 ZIP，或使用資料夾旁的
`DIC4-conference-simple-overleaf.zip`，在 Overleaf 選 **New project → Upload project**。
主檔選 main.tex、編譯器選 pdfLaTeX，再按 Recompile。

## Overleaf MCP

使用 [ghostiee-11/overleaf-mcp](https://github.com/ghostiee-11/overleaf-mcp)。
它是本機 stdio server；GitHub 網址不是可直接連線的 MCP endpoint。
需要 uv 和 Python 3.12，在本資料夾執行：

```powershell
uv venv --python 3.12 .venv
uv pip install --python .\.venv\Scripts\python.exe "overleaf-latex-mcp==1.0.1" "mcp==1.30.0" "overleaf-sync==2.0.1"
$env:OVERLEAF_PROJECT_ROOT = (Resolve-Path .\paper).Path
.\.venv\Scripts\overleaf-latex-mcp.exe
```

最後一行啟動 stdio server，需由支援 MCP 的 client 呼叫。
在 client 設定中將 command 指向 `.venv/Scripts/overleaf-latex-mcp.exe` 的絕對路徑，
env 的 OVERLEAF_PROJECT_ROOT 指向 paper/ 的絕對路徑。
常用工具：get_project_structure、read_tex_file、write_tex_file、check_math、export_overleaf_zip。
固定 MCP 1.x 是因為此 server 不相容 MCP 2.x；ZIP 匯入不需要 Token。

## OpenSpec 與驗證

精簡紀錄見 [myRef/OpenSpec.md](myRef/OpenSpec.md)，A–Z 對照見 [myRef/A2Z-mapping.md](myRef/A2Z-mapping.md)。
原完整版完成 61 次 MCP 呼叫及 OpenSpec strict validation；原始紀錄保留在原資料夾。
本副本只整理檔案和路徑，未重新登入或同步 Overleaf。上游統計仍屬本專題保留的初步紀錄，
資料匯入量不是 ETA 準確率。原 DIC4-conference/ 全部保留。

## References 修訂（2026-11-28）

References 已移除本專題自有文件，保留 12 篇逐筆核對的外部學術文獻、3 筆政府來源；MCP 與 OpenSpec 僅保留操作說明，不列入 References。核對來源及移除理由見 [myRef/ReferenceCheck.md](myRef/ReferenceCheck.md)。自有資料觀察改在正文說明，未完成實驗仍為 Pending。
