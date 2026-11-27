# References 逐筆核對（2026-11-28）

核對對象：`paper/references.bib` 及其正文引用。新版共 **15 筆外部來源：12 篇學術文獻、3 筆政府來源**。References 不再列入本專題自己的文件。

## 核對結論與界線

以下保留的 12 篇論文均有對應的原刊、正式會議或作者原始出版紀錄，未發現僅由生成文字組成而沒有可對應出版物的條目。這不等於替原論文的實驗品質背書，也不代表本次重新執行其實驗。Crossref 的題名與 DOI 比對有 8 筆成功；Al Shammas 和 Hamontree 的 API 當時遇到 HTTP 429，改由出版社及作者研究機構紀錄確認，未將 429 誤判為不存在。

| Key | 年份、文獻 | 可自行核對的原始來源 | 本次處理 |
|---|---|---|---|
| chen | 2019 · Travel Time Prediction System Based on Data Clustering for Waste Collection Vehicles | [J-STAGE / IEICE](https://www.jstage.jst.go.jp/article/transinf/E102.D/7/E102.D_2018EDP7299/_article/-char/en)、[DOI](https://doi.org/10.1587/transinf.2018EDP7299) | 三位作者、卷 E102.D(7)、頁 1374–1383 核對一致。 |
| zhang | 2024 · Bus Arrival Time Prediction Based on the Optimized Long Short-Term Memory Neural Network Model With the Improved Whale Algorithm | [Wiley 原刊](https://onlinelibrary.wiley.com/doi/10.1155/2024/6997338) | 依出版社與 Crossref 的五位作者列示，補入卷期與文章號 6997338。 |
| fink | 2024 · A travel time matrix data set for the Helsinki region 2023 that is sensitive to time, mode and interpersonal differences, and uses open data and novel open-source software | [Scientific Data](https://www.nature.com/articles/s41597-024-03689-z) | 五位作者、11(1)、文章號 858 及 DOI 一致。 |
| shammas | 2023 · Development of a GIS-based walking route planner with integrated comfort walkability parameters | [Elsevier](https://www.sciencedirect.com/science/article/pii/S0198971523000443)、[作者所屬 LISER 紀錄](https://liser.elsevierpure.com/en/publications/development-of-a-gis-based-walking-route-planner-with-integrated-/) | 完整四位作者、卷 103、文章號 101981；出版頁直接擷取有 403，但原刊搜尋紀錄與作者機構紀錄可對應。 |
| schick | 2023 · Toolformer: Language Models Can Teach Themselves to Use Tools | [NeurIPS 正式論文集](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract-Conference.html) | 改用正式會議版九位作者，包含 Eric Hambro；不混用初版 arXiv 八人名單。卷 36 可核實。 |
| yao | 2023 · ReAct: Synergizing Reasoning and Acting in Language Models | [作者 arXiv camera-ready v3](https://arxiv.org/abs/2210.03629) | 七位作者；原始預印本為 2022，頁面明示 v3 為 ICLR 2023 camera-ready，因此以會議年份 2023 引用。 |
| yuan | 2025 · LLMAP: LLM-Assisted Multi-Objective Route Planning with User Preferences | [ACL Anthology](https://aclanthology.org/2025.findings-emnlp.416/) | 四位作者依 ACL 列示；頁 7866–7894、DOI 一致。 |
| hassan | 2025 · Development of a Smart Waste Management System for Route Optimization and Adaptive Demand Management in Dubai | [ISPRS/Copernicus](https://isprs-archives.copernicus.org/articles/XLVIII-G-2025/575/2025/) | 三位作者依出版頁／登錄列示；卷 XLVIII-G-2025、頁 575–581。 |
| maciel | 2025 · The Impact of IoT-Enabled Routing Optimization on Waste Collection Distance: A Systematic Review and Meta-Analysis | [MDPI Logistics](https://www.mdpi.com/2305-6290/9/4/161) | 四位作者、9(4)、文章號 161；原刊摘要確認 11 篇研究／21 個樣本。 |
| hamontree | 2026 · Sustainable urban waste collection using a hybrid heuristic–genetic approach: a Bangkok case study | [Frontiers 修正版](https://www.frontiersin.org/journals/sustainability/articles/10.3389/frsus.2025.1716538/full) | 2026-01-26 出版，卷為 6–2025，DOI 含 2025；不是以 DOI 年份猜出版年。出版社註明 2026-02-20 更正，引用修正版。 |
| duran | 2026 · Improvement of Garbage Collection Management using the Internet of Things | [LACCEI 正式會議頁](https://proceedings.laccei.org/index.php/laccei/article/view/7214) | 四位作者及 DOI 對應；這是另一組作者的垃圾清運研究，不是本專題。 |
| tejedo | 2025 · The usability of Brazilian government open data portals: ensuring data quality | [Springer Nature](https://www.nature.com/articles/s41599-025-04404-y)、[Crossref](https://api.crossref.org/works/10.1057/s41599-025-04404-y) | 修正完整姓名及複合姓氏，12(1)、文章號 297；不是只沿用舊稿縮寫。 |

## 其餘三筆外部資源

- [臺中市政府 2026-09-29 新聞](https://www.taichung.gov.tw/8868/8872/9962/3379879)：核對題名、發布日與近 65 萬次下載說明；英文書目使用對應的英文譯題，標示中文政府公告。
- [政府資料集 83558](https://data.gov.tw/dataset/83558) 與 [84004](https://data.gov.tw/dataset/84004)：核對提供機關、資料內容與資料集 ID，不把資料集當成學術論文。
MCP 與 OpenSpec 僅作為製作工具，依使用者要求不列入 References；操作方法保留在 README。

## 移除與改寫

- 移除七筆本專題內部條目：reviews、audit、design、tech、geo、chatcode、reccode。相關自有分析、匯入量、地理編碼與開發狀態改在正文交代來源及方法，不再當作外部文獻。
- 移除 cityreport、holiday：舊條目只連到本專題的二手文獻整理頁。本次改由已核對的市府公告與官方資料集說明服務脈絡，亦刪除比較表中這兩列。
- 更早草稿中的 Rawat 公車 LSTM 條目未納入本版。本次未找到足以核對該項目的原刊紀錄，故維持排除；「未能核實」不直接斷言它是虛構。
- Related Work 比較表更新為 12 篇學術文獻；移除無法直接支持的細節，避免文獻存在但摘要敘述過度推論。

本專題本身名稱仍正常出現在題目、方法與結論；References 內沒有自我專題條目。自有數據仍需保存原始紀錄供教授查核，移除自引用不會把它們變成已由第三方驗證的結果。

## 檔案驗證

新版已重新編譯為 7 頁；PDF 的 References 段落無 GarbageGo 或本專題 GitHub 條目。15 個引用鍵皆有正文對應，無未解析引用或交叉參照；Overleaf ZIP 的 9 個原始檔與 paper/ 逐檔一致。原始完整版保留，本次更新的交付位於 DIC4-conference-simple/。
