# NEON TUNNEL — 3D

Canvas 2D 假 3D 無限隧道跑酷。無依賴，單一 `index.html`，可直接開或放 GitHub Pages。

## 玩法

- **WASD / 方向鍵** 飛行，或 **滑鼠 / 觸控** 直接瞄準
- 躲開紅色立方體，吃金色光球 +25 分
- 速度隨里程上升，畫面右下角 ⚙ 開設定（**Esc / P** 也可以）

## 設定頁（本次新增）

- 背景音樂音量（`assets/sold-out.mp3`，循環播放）
- 遊戲音效音量（WebAudio 合成：吃球、撞擊、UI 音）
- 特效品質 低 / 中 / 高（粒子密度、拖尾）
- 畫面震動 開 / 關
- 清除最高分
- 全部存 `localStorage`，重開仍保留

設定頁同時當暫停選單：遊戲中開設定會暫停，關閉或按「繼續遊戲」恢復。

## 檔案

```
index.html            遊戲 + 設定 UI
assets/sold-out.mp3   BGM
```

## 本機執行

```bash
python3 -m http.server 8000
# http://localhost:8000
```

用 `file://` 直接開也可（音訊同樣可播），但建議用 http。

## 技術備註

- 音訊受限於瀏覽器自動播放政策，必須先點一下才會響
- 分頁切到背景會自動暫停 BGM
