# 中國的「蟒蛇戰略」與台灣東部海域新常態

> 本導讀由 AI 模型協作完成，不是人類分析，也沒有經過人工逐句校稿。本文**未讀《經濟學人》2026 年 12 月 24 日付費全文**，改以華視新聞報導畫面可見段落、台／中／日官方一手聲明、海外智庫（CSIS、ISW/AEI、USCC、Atlantic Council、ORF）與國際法／學術研究（UNCLOS、Lawfare、TDHJ、SCSPI）重建脈絡與政軍企判斷框架。

- **線上導讀頁**：https://lushinshang.github.io/anaconda-strategy-taiwan-2026/
- **譯文與逐字稿頁**：https://lushinshang.github.io/anaconda-strategy-taiwan-2026/translation-zh.html
- **觸發新聞來源**：[華視新聞 CH52（2026/12/26）](https://news.cts.com.tw/cts/international/202612/202612263116202.html)｜[YouTube 短片](https://www.youtube.com/watch?v=-P8Y9G1aBLo)

## 檔案清單

- `index.html`：主導讀網頁（`blueprint` 主題、8 組雙版動態 SVG、關鍵船舶 MMSI 對照、國防部 12/24–26 圖卡目視判讀與互動 `#claim-explorer`）
- `translation-zh.html`：華視短片逐字稿、《經濟學人》畫面可見段落中譯與關鍵聲明／UNCLOS 摘要
- `anaconda-strategy-taiwan-2026.md`：主導讀 Markdown 原稿
- `translation-zh.md`：譯文頁 Markdown 原稿
- `share_post.md`：5 則純文字 LINE 分享文
- `images/`：`hero-16x9.jpg`（無文字 16:9 社論封面）、`og-hero.jpg`（`1200×630`）及 8 組雙版動態 SVG（16 檔）
- `research/`：查證紀錄（`codex_audit.md`）、透鏡備忘（`lens_memo.md`）、QA 報告（`qa_report.md`）、設定與樣式腳本（`guide.config.json`、`extra.css`、`extra.js`）、封存雜湊（`acceptance.sha256`）

## AI 模型分工

- 主控模型：需求統籌、SVG 繪製、撰稿、建置、Playwright 驗收與發布
- Codex（高推理）：跨國公開資料、官方公告、智庫與 UNCLOS 法理查證
- Claude Code（Opus）：風格 preset、閱讀透鏡、視覺隱喻與互動探索器規格設計
- Claude Code（Sonnet）：`editor-in-chief` AI 覆核與修訂建議
- 圖像生成模型（Nano Banana）：無文字 16:9 社論風海圖 Hero 封面
