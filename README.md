# pn-scan

在 Microsoft Forms 回覆頁上，用手機拍設備標籤，自動讀出料號（PN）和序號（SN）並填進表單欄位。

- `form.js`：浮動視窗、條碼解碼（ZXing）、填入欄位。由書籤載入。
- `ocr.js`：文字辨識（Tesseract），條碼讀不到時才載入。

解碼都在手機瀏覽器內完成，照片不會上傳。

## 書籤

名稱隨意，網址填：

```
javascript:void function(){var d=document,u='https://cc950132.github.io/pn-scan/form.js?'+Date.now(),t=window.trustedTypes;if(t)u=t.createPolicy('pnsn'+Date.now(),{createScriptURL:function(s){return s}}).createScriptURL(u);var s=d.createElement('script');s.src=u;s.onerror=function(){alert('load failed')};d.body.appendChild(s)}()
```

在 Android Chrome 開表單後，從網址列輸入書籤名稱並點選它。

## 授權

內含 [zxing-wasm](https://github.com/Sec-ant/zxing-wasm)（MIT）、[tesseract.js](https://github.com/naptha/tesseract.js)（Apache-2.0）與英文語言資料。
