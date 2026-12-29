# explainer-video-pro

專為**科普口播、商業解讀與硬體原理拆解**設計的 AI 影片生成 Skill（v1.0.0）。

## 核心整合模組
- **explainer-video** (`doorlessai/explainer-video`)：133 套海外千萬粉科普純程式碼模板
- **Remocn** (`Remocn/remocn`)：935 個現成 Remotion 動效組件、轉場與著色器（MIT 授權）
- **Earshot** (`Leonxlnx/earshot`)：922 種純程式碼離線音效與環境擬音（MIT 授權）
- **Remotion**：React 影片渲染核心

## 防打架規則
1. 視覺模板結構以 `explainer-video` 為主；局部數據卡片、圖表、地圖與過場動效從 `Remocn` 調用。
2. 每個主要鏡頭切換、數據彈出與強調動畫，自動從 `Earshot` 挑選離線音效對齊時間軸。
3. 禁止混入 2D/3D 故事短片或火柴人風格規則，維持科普視覺一致性。
