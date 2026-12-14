# 區間算術 Interval Arithmetic Lab

保證包絡的數值方法實驗室（單檔 `index.html`，零外部相依，繁體中文介面）。

- 區間運算核心：IEEE-754 向外捨入（nextUp/nextDown）、sqr/整數冪/sin/cos/exp/log 等擴張
- 相依性問題示範：x−x、x/x、x·x vs sqr(x)、展開 vs 因式分解的包絡寬度
- 區間 Newton 法＋細分剪枝根隔離（完整性可證明），包絡矩形圖
- 驗證式全域最小化：分支界限法＋區間自動微分中值形式下界（Booth / Goldstein–Price / Himmelblau / Rosenbrock）

誠實標示：超越函數依賴 Math.* 並額外放寬 4 ulp，非形式驗證等級函式庫；除以含 0 區間回傳無界區間。

免責聲明：非營利教育用途，僅供學習示範。
