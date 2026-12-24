# lets-write-spring-couplets

《羊年春聯攤》：在瀏覽器裡拿毛筆寫春聯的小遊戲。

除夕前最後一天，攤子前排了五位客人。幫他們挑一句吉祥話，再一筆一筆寫給他們；也可以替自家大門寫一整副春聯，存成圖片。

## 玩法

- 每局從 12 位客人、36 道題目裡隨機抽五位，會避開最近出過的題目。
- 選哪一句都可以寫：不是客人想的那句，會再問一次，確定就照寫；第一次就選中客人心意的，多給 50 元訂金。
- 寫字時右邊有筆順範本，紅紙上會亮起下一筆。「筆順」開關關掉後，範本和描紅底稿都換成原字型，不標筆順。
- 慢走筆畫粗，快走出飛白；按住停一下是頓筆，墨會暈開變粗，不影響分數。觸控筆另外吃得到筆壓。關掉描紅再寫，賞金加倍。
- 評分後可以切換描紅，單獨看自己寫的字，不影響分數。
- 提筆後會依走向補上起筆、收筆、撇捺與鉤；墨快用完時會露出枯筆。
- 客人付的紅包會疊在攤桌上，錢越多越厚。
- 手機存圖時會先跳出成品，長按就能存到相簿；分享到社群的連結多半用 App 內建瀏覽器開啟，那裡不能直接下載檔案。
- 只用鍵盤也能玩：在紅紙上按 Enter 代寫下一筆。

## 執行

整個遊戲就是一個 `index.html`，沒有建置步驟。需要連網載入字型、three.js 與筆順資料。`share.jpg` 是分享到社群時的預覽圖。

```
python -m http.server 8000
```

再開啟 http://localhost:8000/ 。

## 使用的資源

- 筆順資料：中華民國教育部《國字標準字體筆順學習網》 https://stroke-order.learningweb.moe.edu.tw/ ，採 [CC BY-NC-ND 3.0 TW](https://creativecommons.org/licenses/by-nc-nd/3.0/tw/) 授權，僅限非商業使用、不得改作。經由非官方套件 [taiwan-strokes](https://github.com/taiwancards/taiwan-strokes) 載入，未經修改。
- 3D：[three.js](https://threejs.org/)
- 字型：Yuji Boku、LXGW WenKai TC、Noto Serif TC（Google Fonts）
