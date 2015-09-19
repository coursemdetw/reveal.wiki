# 有關 reveal 倉儲
這個倉儲總計整合了 reveal.js (http://lab.hakim.se/reveal-js), pelican (https://github.com/getpelican/pelican) 以及 Disqus (https://disqus.com/) 等3個系統, 而且採用 Leo Editor (http://leoeditor.com/) 來管理所有的設定、投影片與網誌文章內容.

reveal.js 主要用來產生線上投影片

pelican 用來將 markdown 內容轉換為靜態的的網誌內容

Disqus 提供各文章內容的討論互動之用用

Leo Editor (必須使用 5.1 以上版本, 因此專案中採用 @clean 節點指令) 用來統整管理本倉儲中所有的資料.

經由上述過程所產生的靜態超文字檔案, 則利用 github pages 展示在 http://coursemdetw.github.io/reveal 網站上