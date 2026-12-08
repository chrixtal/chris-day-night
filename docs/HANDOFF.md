# 接手交接

## 現況（2026-11-29，v1.0）

- GitHub Pages 原型持續部署；正式站目標為 www.chris.com.tw 根目錄（DreamHost），WordPress 留在 /main 不動。
- v1.0：移除 noindex、加 canonical／OG／robots.txt／sitemap.xml；夜面改為兩支影片（façade 點擊才載入 youtube-nocookie）與六個攝影平台連結；聯絡區（Email／LINE／電話點擊才顯示，防爬蟲）；微笑羊、雙芝生技標示 Chris 全案執行。
- 已驗：tools/check.py、headless Chrome（切換、hash、上一頁、聯絡顯示、影片載入、320px 無溢出、無 JS 錯誤）。
- 未驗：實機手機、螢幕閱讀器、音效實聽。

## v1.1（2026-12-08）手機版改版

- 同步正式站結構：首頁 CSS/JS 改放 site/hero/（與 DreamHost 一致），加入時段／星期主視覺照片 hero。
- 手機（≤800px）：日夜切換縮成與導覽同級的小膠囊；header 兩列 sticky；大標題與文字疊在照片上；卡片與影像改橫向滑動；整頁高度約減半。
- 已驗：tools/check.py、headless Chrome 320／390／1440 截圖、無水平溢出、無 JS 錯誤（以佔位圖測試）。
- 動態：hero 照片緩慢推近（手機也有）、標題文字淡入（切換日夜時重播）、日版資料流光點、夜版城市燈光閃爍；減少動態設定時全關。
- 未驗：實機手機、真實照片下的裁切位置（object-position 日 80%／夜 42%）。
- 注意：site/hero/*.jpg 八張主視覺照片只在 DreamHost，尚未放入 repo；GitHub Pages 預覽會缺圖。部署時只覆蓋 index.html、hero/styles.css、hero/app.js，勿動照片與 /main。

## 待補

1. 夜面高解析攝影精選（Drive 內僅有 300px 審片縮圖與手機照，不適合主視覺）。請放 12–20 張 JPG 到 Drive 資料夾「chris.com.tw 夜面精選」。
2. 影片 g7hQS9Hn4s4 的正式標題與說明。

## 部署

上傳 site/ 內檔案至 /home/chrixtal/chris.com.tw/（根目錄），先備份根目錄原有 index／.htaccess；不得改動 /main。
