# WLCSP 熱循環壽命預測

以 XGBoost 代理模型（研討會論文版：hist、9,200 棵樹）在瀏覽器內即時預測 WLCSP 封裝體熱循環壽命的互動網站。

- 網址：https://yoyo99ni.github.io/wlcsp-web/
- `index.html`：網頁（2D 剖面模型、P1–P4 參數輸入、預測結果、誤差帶、參數敏感度、樹累加過程）
- `mdl.txt`：打包後的 XGBoost 樹結構（gzip＋base64），瀏覽器推論與 Python 相差 < 0.05 cycles

預測值為 FEA（Coffin–Manson）壽命的代理預測，不是實驗壽命。適用範圍：P1、P2 90–120 µm（半徑）、P3 150–450 µm、P4 5–32.5 µm。
