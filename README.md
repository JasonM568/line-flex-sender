# LINE Flex 發送工具

用**個人 LINE 帳號**，把 Flex 圖卡發到好友或群組。做法是把這個靜態頁放到 GitHub Pages，再用 LIFF 的 `shareTargetPicker` 讓你在 LINE 裡選發送對象。訊息會顯示為你本人傳送，不是官方帳號機器人。

只要把 `index.html` 放到任何 HTTPS 網站即可，不需要建置步驟。

## 你會得到什麼

- 在 LINE 內開啟工具，貼上 Flex JSON，預覽後選好友／群組發送
- 支援三種常見貼上格式：
  1. 只有 `bubble`／`carousel` 內容（工具會自動包成 Flex 訊息）
  2. 單則 `{ "type": "flex", "altText": "...", "contents": { ... } }`
  3. 最多 5 則訊息的陣列
- 內建兩個主要範本：橫向多卡 Carousel（對齊常見圖卡結構，不含容易失效的圖片）、深色資訊卡；另外提供「加入 Hero 圖片」示範
- 三種帶入 JSON 的方式，避免在 LINE 內建瀏覽器裡長按貼上超長文字：匯入 `.json` 檔、一鍵從剪貼簿貼上、網址參數（`?url=`／`?data=`／`#data=`）
- 草稿會存在瀏覽器 `localStorage`，重整頁面不會丟掉；但只要網址帶了 `url` 或 `data`，就會優先用網址內容，不會被舊草稿蓋掉

## 1. 在 LINE Developers Console 建立 LINE Login 頻道

1. 開啟 [LINE Developers Console](https://developers.line.biz/console/)，登入你的個人 LINE 帳號。
2. 若還沒有 Provider，先建立一個。
3. 「建立新頻道」→ 選 **LINE Login**（不是 Messaging API）。
4. 應用程式類型選 **網頁應用程式**，填寫頻道名稱、說明與電子郵件後建立。

這是個人使用工具，不需要官方帳號，也不需要 Bot。

## 2. 新增 LIFF App 並開啟 Share target picker

1. 進入剛建立的 LINE Login 頻道，打開 **LIFF** 分頁，點 **Add**。
2. 建議設定：
   - **Size：** Full
   - **Endpoint URL：** 先暫填 `https://example.com/`，等 GitHub Pages 網址出來再改成真正的網址（必須是 `https://`）
   - **Scopes：** `profile`、`openid` 即可
3. 建立後會得到 **LIFF ID**，格式類似 `1234567890-abcdefgh`。請先複製下來。
4. 在同一個 LIFF 設定中找到 **shareTargetPicker**（或 Share target picker），閱讀並勾選同意「資訊使用相關協議」（Agreement Regarding Use of Information），然後啟用。
   - 沒有開這個選項，頁面上會顯示「shareTargetPicker 不可用」，也無法選取群組或好友。

Endpoint URL 必須與實際開啟這個工具的 HTTPS 網址一致，例如：

```text
https://你的帳號.github.io/line-flex-sender/
```

建議含結尾斜線。若你是用專案站台，把對應的 Pages 網址貼上去即可。

## 3. 把 index.html 放到 GitHub Pages

1. 新建一個 GitHub repository（公開或私人都可以，Pages 需依帳號方案開啟）。
2. 把這個資料夾裡的 `index.html` 放到 repo 根目錄（README 可一併放上）。
3. 進 repo 的 **Settings → Pages**：
   - Source 選對應分支（通常是 `main`）
   - Folder 選 `/ (root)`
   - 儲存後等 1～2 分鐘
4. 記下網址，例如 `https://<user>.github.io/<repo>/`
5. 回到 LINE Developers Console，把 LIFF 的 **Endpoint URL** 改成這個網址並儲存。

也可以放到任何其他 HTTPS 靜態空間，重點是網址要跟 Endpoint URL 一致。

### 讓 LIFF ID 不用每次輸入（可選）

`index.html` 已預先寫入 LIFF ID：

```javascript
const DEFAULT_LIFF_ID = '2012409932-jZt4xH8Q';
```

之後即使清空輸入框，工具也會用這個預設值。要更換時改這一行即可。也可以在網址加參數：

```text
https://你的帳號.github.io/line-flex-sender/?liffId=2012409932-jZt4xH8Q
https://liff.line.me/2012409932-jZt4xH8Q?template=dark
```

`template` 可為 `carousel`、`dark` 或 `hero`。LIFF ID 的優先順序是：網址參數 `?liffId=`（含轉址後的 `liff.state`）→ 輸入框／瀏覽器儲存 → `DEFAULT_LIFF_ID`。

## 4. 在 LINE 裡開啟並發送

1. 用手機 LINE App 開啟：

   ```text
   https://liff.line.me/<LIFF_ID>
   ```

   工具頁也有「複製 LIFF 連結」按鈕。
2. 確認狀態徽章顯示「已初始化」「LINE App 內」，且「shareTargetPicker 可用」。
3. 選一個內建範本，或用下面任一方式帶入自己的 Flex JSON，看右邊（手機則在下方）預覽。
4. 點「選擇群組 / 好友並發送」，選對象後送出。

若在外部瀏覽器開啟，需先點「登入 LINE」，登入後才可能使用 shareTargetPicker。建議還是在 LINE App 內開啟最穩定。

## 5. 三種帶入 JSON 的方式（建議在 LINE 內這樣用）

LINE 內建瀏覽器對長文字貼上不太友善，也常禁止網頁直接讀取剪貼簿。請優先用這三種方式。

### 匯入 `.json` 檔

在工具頁點「匯入 .json 檔」，選本機或雲端硬碟裡的 `.json`（也接受純文字檔）。檔案會以 UTF-8 讀入，若是單則 `{ "type": "flex", "altText": "...", "contents": { ... } }`，也會自動填入 altText。

### 從剪貼簿貼上

點「從剪貼簿貼上」。若 LINE 內建瀏覽器擋住自動讀取，畫面會提示你改點「清除草稿」後長按文字框貼上，或改用「匯入 .json 檔」。

### 用網址自動帶入

開啟頁面時，工具會同時讀取 `location.search`、`location.hash`，以及 LIFF 轉址後常見的 `?liff.state=...`（裡面若還有 `?url=`、`?data=` 或 `#data=` 都會解析）。只要出現 `url` 或 `data`，就會**優先於**瀏覽器裡的舊草稿和預設範本。

也可用 `?alt=` 或 `#alt=` 預填 altText。`#data=`、`#url=`、`#alt=` 寫在 hash 裡，不會送到伺服器，較適合長 JSON。

**從公開 HTTPS 網址載入（`?url=`／`#url=`，只允許 https://）：**

```text
https://liff.line.me/2012409932-jZt4xH8Q?url=https://example.com/flex.json
https://你的帳號.github.io/line-flex-sender/?url=https://example.com/flex.json
https://你的帳號.github.io/line-flex-sender/#url=https://example.com/flex.json&alt=摘要文字
```

該網址必須允許瀏覽器跨來源讀取（CORS）。GitHub 的 `raw.githubusercontent.com` 通常可以；若被擋，請改用「匯入 .json 檔」或下面的 `#data=`。

**把 JSON 編成 Base64／Base64URL 後放進網址（`?data=`／`#data=`）：**

支援標準 Base64，也支援 URL 安全的 Base64URL（`-`、`_`，可省略 `=` 補位），並以 UTF-8 解碼，中文與 emoji（例如 📝）都沒問題。長內容請優先用 `#data=`。

```text
https://你的帳號.github.io/line-flex-sender/#data=<BASE64URL>
https://你的帳號.github.io/line-flex-sender/?data=<BASE64URL>&alt=摘要文字
https://liff.line.me/2012409932-jZt4xH8Q?data=<BASE64URL>
```

在電腦上可用 Node 產生 Base64URL：

```bash
node -e "console.log(Buffer.from(require('fs').readFileSync('card.json')).toString('base64url'))"
```

經 `https://liff.line.me/<LIFF_ID>?url=...` 或 `?data=...` 開啟時，LINE 可能把查詢參數轉成 Endpoint 上的 `?liff.state=...`。本工具會自動解開，不需要改連結寫法。

## 注意事項

- **Share target picker 只能選好友與你加入的群組，不能選 OpenChat。**
- Flex 裡的按鈕 **只能用 URI action**（`https://` 連結）。postback、message 等類型會被工具擋下，因為 LINE 不允許用 shareTargetPicker 發送。
- 封面圖（hero）與圖片網址必須是**公開可讀的 HTTPS JPEG／PNG**。本工具的 Carousel 範本刻意不含圖片，可直接發送；Hero 範本使用 LINE 官方示範圖。
- altText 為必填，本工具以 **400 字**為上限（通知欄與聊天列表會顯示這段文字）。
- 一次最多發送 **5 則**訊息；Carousel 最多 **12** 張卡片。
- 成功送出時，官方 API 會回傳結果物件；若你關閉選擇畫面，回傳值會是 `undefined`，工具會顯示「已取消發送」。
- 請不要在回呼裡使用 `alert()`，部分裝置上會讓 LIFF 後續動作失效。本工具已改用頁面內狀態訊息。

## 疑難排解

| 情況 | 建議 |
| --- | --- |
| 徽章顯示「shareTargetPicker 不可用」 | 到 Console 開啟 Share target picker 並同意協議；用 LINE App 開啟 `liff.line.me` 連結後再點「重新初始化 LIFF」 |
| LIFF 初始化失敗 | 檢查 LIFF ID 是否貼對，以及 Endpoint URL 是否就是這個頁面的 HTTPS 網址 |
| 外部瀏覽器無法發送 | 先點「登入 LINE」；或改在 LINE App 內開啟 |
| 圖片在 LINE 裡不顯示 | 換成公開 HTTPS JPEG／PNG，不要用會過期或需登入的網址 |
| JSON 檢查失敗 | 看頁面上的紅字說明；也可先按「格式化 JSON」檢查是否為合法 JSON |
| 剪貼簿按鈕沒反應 | LINE 內建瀏覽器常會擋住；改用「匯入 .json 檔」，或先「清除草稿」再長按文字框貼上 |
| `?url=` 載入失敗 | 確認是 `https://`，且該網站允許 CORS；否則改用 `#data=` 或匯入檔案 |
| `data` 參數無法解碼 | 請用 UTF-8 的 Base64 或 Base64URL；長內容建議放在 `#data=`，不要只用標準 Base64 的 `+` 直接塞進查詢字串 |

更完整的 API 說明見 [liff.shareTargetPicker()](https://developers.line.biz/en/reference/liff/#share-target-picker) 與 [Flex Message](https://developers.line.biz/en/docs/messaging-api/using-flex-messages/)。
