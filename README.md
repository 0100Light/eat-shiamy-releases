# EatShiamy 嘸蝦米輸入法 😋

免安裝、不需管理員權限的第三方**嘸蝦米輸入法**（Windows only）。

到 [Releases](https://github.com/0100Light/eat-shiamy-releases/releases/latest)
下載 `EatShiamy-x.y.z.zip`。

（GitHub 會在每個 release 底下自動附一個 `Source code (zip)`，
那是它自己加的、內容是空的，不要下載那一個。）

## 畫面

<img src="img/cover.jpg" width="900" alt="三種狀態的狀態列：組字中、英數模式、有更新可以套用">

多種主題，在狀態列上按右鍵就能換。

[配色一覽 →](https://0100light.github.io/eat-shiamy-releases/themes.html)

## vim 模式

vim 的 normal mode 用的是 `hjkl`、`:wq`、`dd` 這些字母鍵，而中文模式下它們正好被輸入法攔走。

**vim 模式讓編輯器在你按 Esc 的那一刻把輸入法整個停用**，回到 insert mode
再自動恢復，而且會記得你剛剛是中文還是英數。編輯器那邊加幾行設定就接得起來，
Neovim、Vim 8/9、VS Code（VSCodeVim 與 vscode-neovim 兩種都可以）與 WSL 都支援。

在程式裡打 `,,vim` 開啟，預設不啟動。

[設定方式 →](https://0100light.github.io/eat-shiamy-releases/vim.html)

## 安裝

1. 下載 `EatShiamy-x.y.z.zip`
2. 解壓縮到任何你有寫入權限的資料夾（**不要放在 `C:\Program Files\` 底下**）
3. 執行裡面的 `EatShiamy.exe`

整個資料夾就是程式本身，搬到哪裡都能跑，也可以放隨身碟。
要移除就把資料夾刪掉。它不裝服務、不需要管理員權限，預設也不寫登錄檔。
只有在右鍵選單勾了「開機時自動啟動」才會寫一個登錄值，
勾過的話，刪資料夾之前先取消勾選，就不會在系統裡留下任何東西。

**用法、設定、自動更新、疑難排解都寫在[使用說明](https://0100light.github.io/eat-shiamy-releases/manual.html)裡**
（程式的右鍵選單也有一項直接開它）。

### 第一次執行會被 Windows 攔下來

0.2.8 起程式有數位簽章，但新憑證的信譽要靠下載量慢慢累積，
在那之前 SmartScreen 仍然可能攔下它。

- **SmartScreen**「Windows 已保護您的電腦」→ 點「**其他資訊**」→「**仍要執行**」
- **Smart App Control**（Windows 11 全新安裝預設開啟）會直接擋掉而且沒有放行選項。
  只能先把它關掉，或改用其他輸入法。

另外第一次啟動會慢十幾秒，那是 Windows Defender 在掃描新程式，不是輸入法本身慢，
掃過一次就不會再慢。

### Defender 可能把它報成病毒（誤判）

有使用者回報公司的 Windows 11 直接把它擋掉，偵測名稱是
`Trojan:Win32/Wacatac.B!ml` 這一類。

結尾的 `!ml` 是 Microsoft 雲端機器學習給的通用分類，不是認出了什麼具體的東西。
這支程式用 PyInstaller 打包，而那種格式的執行檔只要下載的人不多就很容易落進這個
桶子裡 —— 同一份程式在前一版被判成 `Wacatac.C!ml`、這一版被判成 `Wacatac.B!ml`，
字尾會換也說明了這件事。

**每一版發佈之前都會送進 VirusTotal 掃一次，結果附在該版 release 說明的最後**，
你可以自己點進去看是哪幾家報毒、判成什麼。

遇到的話：

- **先確認你下載的檔案是對的。** release 頁面上每一版都附了 `sha256`，
  對得起來再往下做。
- **回報給我**（狀態列按右鍵 →「意見回饋」）。我會把那一版送去 Microsoft 申訴誤判，
  通常一兩天就會改掉。但**下一版仍然可能再中** —— 每次重新打包都是一個全新的檔案，
  對機器學習模型來說等於重新抽一次籤。現在程式已經簽章，
  剩下的是信譽要累積，誤判會隨下載量慢慢減少，但不保證不再發生。
- **急著用的話**，在 Windows 安全性裡把解壓縮出來的那個資料夾加進排除清單：
  Windows 安全性 → 病毒與威脅防護 → 「病毒與威脅防護設定」的**管理設定** →
  排除項目 → 新增排除項目 → 資料夾。加了之後那個資料夾就不再被掃描，
  所以**只加你確定來源的資料夾**。

**公司配發的電腦可能不是這樣就解決得了的。** 企業管理的 Defender 常常開著
「封鎖不符合普及率、存續期或信任清單的可執行檔」這類攻擊面縮減規則 ——
它擋的不是病毒，是「沒見過的程式」。那種情況一般使用者沒有權限加排除，
也不會因為誤判申訴通過就放行，只能請公司的資訊人員加例外。

## 建議在系統裡加一個「英文（美國）」

本程式送出的字元，系統內建的輸入法看得到 —— 新版微軟注音會把標點收進它自己的
組字狀態，畫面上會看到標點底下多一條虛線、要再按一次 Enter 才會真的出現。

程式裡的**自動切換系統輸入法**可以解掉這件事：每次開始拆字的那一刻，
自動把系統輸入法切成你指定的那一個。最常見的選擇是**英文（美國）**，
它是純鍵盤配置，不會來搶我們送出去的字元。

前提是系統裡要有這個輸入法。加法：**設定 → 時間與語言 → 語言與地區 →
新增語言 → 搜尋「English (United States)」→ 下一步**，語言功能那一頁只留
「基本輸入」就好，語言套件、語音、手寫以及「設為我的 Windows 顯示語言」
都不必勾。裝好之後輸入法清單裡會多一個 **ENG**。

`1033` 是英文（美國）在 Windows 裡的語言代碼（LCID, Language Identifier）——
本程式設定完會把讀到的數字講出來，看到 `1033` 就是對的。
（中文（繁體，台灣）是 `1028`。）

設定步驟（三步，在狀態列上按右鍵）寫在
[使用說明的「開始打字時自動切換系統輸入法」](https://0100light.github.io/eat-shiamy-releases/manual.html#auto-ime)。

## 運作方式

外掛式的輸入法：攔截按鍵、在自己的緩衝區組字，再把選定的字合成輸入到前景視窗，
候選字顯示在一條置頂的狀態列上。這條路線不必註冊到系統，所以免安裝、
不需要管理員權限，刪掉資料夾就移除乾淨
（勾過「開機時自動啟動」的話，刪之前先取消勾選）。

它跟系統內建的輸入法各自獨立，切換方式也不一樣（預設單按 Shift）。

## 致敬

- **偽．蝦米 XLiu**（Luke Chang，2008）—— 參考了它的按鍵攔截與送字方式，
  因為用起來十分穩定，也比較不會被防毒誤判成側錄程式（key logger）。
  它示範了不必做成 TSF 輸入法、不必碰鍵盤配置，光靠逐鍵向系統註冊要攔哪些鍵、
  加上合成輸入送字，就做得出一支免安裝、不需要管理員權限的嘸蝦米。
- **倚天中文輸入法（Python 復刻版）**（張書維）—— UI 的原型。用 Tkinter 畫一條
  置頂狀態列當候選字視窗、UI 跑在自己的執行緒上、跟核心之間用 queue 單向通訊，
  本軟體沿用了這套結構。

## 授權與來源

程式本身是原創，但它用到幾份別人的東西，在此致謝並標明歸屬：

| 來源 | 用途 | 授權 |
|---|---|---|
| [RIME 蝦米方案](https://github.com/RIME/rime-liu)（liur） | 字根表 `liur_Trad.dict.yaml` 等 | 第三方重製碼表，見下 |
| [OpenCC](https://github.com/BYVoid/OpenCC) | 繁簡對照表 `ts_map.json`（衍生自 `TSCharacters.txt`） | Apache-2.0 |
| [libchewing-data](https://github.com/chewing/libchewing-data) | 拼音與注音的反查表、同音字查詢的讀音資料（衍生自 `word.csv`） | LGPL-2.1-or-later |
| [McBopomofo](https://github.com/openvanilla/McBopomofo) | 注音→拼音的對照（只在產表時用，不隨程式散布） | MIT |
| [vim-airline](https://github.com/vim-airline/vim-airline-themes) | 狀態列的配色 | MIT |

`tables/pinyin.dict.yaml` 與 `tables/bopomofo.dict.yaml` 是 libchewing-data 的
衍生著作，同樣以 **LGPL-2.1-or-later** 散布，授權全文隨附在
`tables/COPYING.LGPL-2.1.txt`。

**嘸蝦米輸入法本身是行易有限公司的商標與產品。** 這支程式與行易公司無關，
也不是官方版本。隨附的字根表是網路上早已公開流通的第三方重製版本，
不是官方的 `liu-uni.tab`。如果你需要官方版本、官方碼表或商業支援，
請洽 [行易嘸蝦米](https://www.liu.com.tw/)。
