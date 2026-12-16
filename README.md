# Via fence 穿透模擬

互動式網頁：調整 via 間距、直徑、頻率、介電常數與排數，即時看一排接地 via 對平行板波的反射與穿透（S21、S11）。

- 模型：Marcuvitz 電感柱（導線柵）模型，多排以 ABCD 矩陣串接
- 適用範圍：D < s/π；s 超過 λ/4 只看趨勢
- 單一 HTML 檔，無後端，直接用瀏覽器開啟 `index.html` 即可

所有數字為解析模型估算，產品設計仍需以 3D 全波模擬或量測為準。

## 參考

- N. Marcuvitz, *Waveguide Handbook*, §5.21 Inductive Posts
- 公式形式與失效邊界：https://arxiv.org/pdf/1106.5984
