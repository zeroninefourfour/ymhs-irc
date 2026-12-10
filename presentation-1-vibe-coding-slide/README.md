# CHUNITHM Mate — Slidev 簡報模板

一套可直接用於技術分享、專題報告與成果發表的 **Slidev** 簡報模板。內建 **CHUNITHM Mate** 動態背景影片（跨頁連續播放）、**Noto Sans TC** 字體系統、60fps 實測縮放轉場曲線與 6 種開箱即用的 Markdown 版型。

## 快速開始

```bash
npm install
npm run dev
```

只需編輯 `slides.md` 的 Markdown 內文與 frontmatter，不需修改 Vue 程式碼即可製作完整簡報。

## 內建 6 種版型（`layout:`）

| 版型名稱 | 用途 | 特色 |
| --- | --- | --- |
| `chuni-cover` | 封面頁 | 燕尾獎勵緞帶 + WELCOME 風格主標題卡 + 講者資訊列 |
| `chuni-modal` | 標準內容頁 | 雙框玫瑰粉細線彈窗，支援 `magenta` / `gold` / `navy` 標題與 `whiteBg` 純白開場模式 |
| `chuni-two-cols` | 雙欄比較頁 | 支援 `::left::` 與 `::right::` Markdown 插槽，適合優缺點與前後對照 |
| `chuni-tray` | 互動大綱／特色頁 | 斜切暗色托盤 + 黃框切角清單，點擊左側項目或底部 `〈 左` / `右 〉` 即時切換右側卡片 |
| `chuni-reward` | 重點結論／關鍵數據頁 | 搭配 `transition: chuni-glow`，**唯一**啟用白金圓形衝擊波發光進場的亮點頁 |
| `chuni-end` | 結尾／Q&A 頁 | `TRACK` 倒梯形標籤 + 聯絡資訊 + 點擊底部按鍵一鍵回封面 |

## 轉場與互動說明

- **一般換頁 (`chuni-zoom`)**：當前頁面放大淡出（`scale 1.0 → 1.16`），下一頁由中央放大淡入（`scale 0.78 → 1.0`），無發光濾鏡。
- **重點結論頁 (`chuni-glow`)**：僅在 `chuni-reward` 頁啟用白金衝擊波與發光進場。
- **底部滑條**：點擊任何按鍵會向外散出白光波紋並自動控制換頁或切換清單。
