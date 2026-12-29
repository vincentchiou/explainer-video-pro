---
name: explainer-video-pro
description: 專為科普口播、商業解讀與硬體原理拆解設計的 AI 影片生成 Skill。融合 Remotion 核心、explainer-video 模板、Remocn 動效組件與 Earshot 離線音效，避免規則衝突。
version: 1.0.0
---

# 科普口播動畫 Skill (Explainer Video Pro)

## 包含的開源模組來源
1. **explainer-video** (`doorlessai/explainer-video`) — 133 套海外千萬粉科普純程式碼模板（Kurzgesagt / MetaBallStudios / Johnny Harris / Jared Owen / Animagraffs）。
2. **Remocn** (`Remocn/remocn`) — 935 個現成 Remotion 動效組件、轉場與著色器（MIT 商用免費）。
3. **Earshot** (`Leonxlnx/earshot`) — 922 種純程式碼離線音效與環境擬音（免顯卡、免聯網、本機 CPU 合成）。

## 防打架執行規則（Agent Instructions）
- **優先層級**：視覺模板結構以 `explainer-video` 為主；局部數據卡片、圖表、地圖與過場動效從 `Remocn` 調用。
- **音效綁定**：每個主要鏡頭切換、數據彈出與強調動畫，必須自動從 `Earshot` 挑選對應的離線音效（如 whoosh, pop, click, ambient）並對齊時間軸。
- **禁止混入**：請勿在此流程中啟用 2D/3D 故事短片或火柴人風格規則，以維持科普視覺一致性。

## 安裝指令參考
當使用者要求啟動此 Skill 時，請協助在本地專案中檢查並拉取以下套件/資源：
- `git clone https://github.com/doorlessai/explainer-video.git`
- `git clone https://github.com/Remocn/remocn.git`
- `git clone https://github.com/Leonxlnx/earshot.git`
- 基礎環境：`Remotion` (Node.js 環境)

## 標準出片流程
1. **腳本拆解**：將使用者的口播文案拆分為 3～5 秒一個視覺段落（Scene）。
2. **風格匹配**：依據主題選擇 `explainer-video` 模板（例如：科學概念用扁平科幻風，商業地理用地圖航線風，硬體拆解用 3D 剖面風）。
3. **組件增強**：在需要數據對比或重點文字處，嵌入 `Remocn` 動效組件。
4. **音效合成**：呼叫 `Earshot` 為轉場與關鍵字出現點生成對應的離線音效並混音。
5. **渲染輸出**：以 1080p 輸出最終影片。
