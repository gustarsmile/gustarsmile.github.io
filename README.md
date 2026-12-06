# edu.omilkyway.org

這個 repo 只做兩件事：

1. **替整個帳號的 GitHub Pages 設定自訂網域。** `CNAME` 檔寫的是 `edu.omilkyway.org`。GitHub 的規則是：帳號網站（也就是這個 `gustarsmile.github.io` repo）設了自訂網域之後，同一個帳號底下、自己沒有另外設網域的專案網站，都會改用這個網域，例如 `https://edu.omilkyway.org/taishang-ganying-pian/`；原本的 `https://gustarsmile.github.io/<repo>/` 會自動轉過來。所以各作品的 repo 不必各自設定。
2. **放 `https://edu.omilkyway.org/` 的首頁**（`index.html`），列出各個作品的連結。

## 首頁（2026-11-28 改版）

書的主人要的是「版面單純一點，跟蔬米的品牌色調一致」：兩排輪播，一排互動電子書、一排互動遊戲；顏色依《蔬米品牌色彩說明》v1.1，純色、不用漸層和背景圖。

- 顏色：米白 `#F4F2E3` 底、白卡片、黃瓜籽米 `#DFDEB1` 細線；字用蔬米深綠 `#435745`、次要文字葉影灰 `#5F6B5C`；文字連結小黃瓜墨綠 `#026735`；按鈕菠菜綠 `#3C7C53`（滑過 `#366C49`）。字型 Noto Sans TC。
- LOGO：`assets/logo.svg`，是 `蔬米_外框(SVG).svg`（文字已轉外框）的複本。
- 輪播：CSS 的橫向捲動加吸附；JS 只負責箭頭、點點和每 5 秒自動往後一張（兩排錯開 2.5 秒）。滑鼠移上去、鍵盤選到時暫停；使用者自己滑過或按過就不再自動換；「減少動態」時不自動換。卡片全部放得下時（例如桌機上的三款遊戲）不顯示箭頭和點點。
- 封面：`assets/covers/<repo>.webp`，是各作品 `assets/og.png` 縮成 720 寬的 WebP（品質 78）。作品換了分享圖，要重新產生這張。
- **新增作品**：在對應那一排的 `<ul class="track">` 裡複製一個 `<li>`，改連結、封面、名字、一句說明；電子書的按鈕字是「開始閱讀」，遊戲是「開始玩」。
- 舊版的背景圖 `assets/sapling.webp` 已經不用了，留著沒刪。

## 經典影片（2026-12-06 加上，先隱藏）

最下面一排「經典影片」，只有一張卡片「蔬米經典影片」，連到 `https://video.omilkyway.org/`。那是書的主人家裡 NAS 上的 Emby，放的是結緣 USB 裡的佛教經典影片，點「蔬米小朋友」頭像不用密碼就能看。

- **目前藏著**：`<section id="sec-videos" … hidden>`。書的主人要先去信詢問影片能不能公開放在網路上。問好了要打開，把那個 `hidden` 拿掉、push 即可。
- **先看樣子**：網址加 `?preview=videos`（`https://edu.omilkyway.org/?preview=videos`），這一排就會出現；只是顯示出來，不改任何東西。
- 封面 `assets/covers/video.webp`：gpt-image-2 畫的插圖（三個小朋友在客廳看電視裡的小沙彌說故事），1536×1024 原圖從上往下第 110 像素起裁成 1200:630，再縮成 720 寬 WebP（品質 78）。原圖存在書的主人的雲端資料夾「WP 搬遷計畫/經典影片」。
- 點卡片一樣會送 `open_work`（作品名「蔬米經典影片」）。

## GA（2026-11-30 加上）

`index.html` 載入 Google 代碼：評估 ID `G-H2291LX440`，是 OMILKYWAY.ORG 帳戶底下的 `gustarsmile.github.io` 資源（資源 ID 566239490）。它記首頁本身的瀏覽量；各作品的數據在各自的資源裡。

點作品卡片時另外送一筆 `open_work` 事件：「連結文字」是作品名、「連結網址」是作品網址。這兩個是 GA 內建的維度，不必另外設定。看法：GA「報表 → 參與 → 事件」點 `open_work`，或在事件表格加上次要維度「連結文字」，就看得出首頁把人帶去哪個作品最多。新增作品不必改這段，作品名取自卡片上的 `.card-title`。

DNS 在 Cloudflare：`edu` 是一筆 CNAME，指到 `gustarsmile.github.io`，設成「僅 DNS」（不要開 Proxy，GitHub 才發得出 HTTPS 憑證）。

要還原成 `gustarsmile.github.io`：到這個 repo 的 Settings → Pages 把 Custom domain 清掉（或刪掉 `CNAME` 檔）即可。注意讀者存在瀏覽器裡的進度是跟著網域的，換網域會歸零。
