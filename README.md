# OptiVerse Studio – test builds

This repository holds test builds of OptiVerse Studio for invited testers.
繁體中文說明在下方。

- A test build has no support. Use it only with recordings that you can lose.
- A test build is named **OptiVerse Studio Staging**. It keeps its own
  library, models and settings. A later release of OptiVerse Studio does not
  open the data of a test build.
- The builds are not signed by Apple or by Microsoft. macOS and Windows warn
  you before the first start. The install guide gives the steps.
- macOS: Apple silicon (M1 or later) only. Windows: 64-bit, with support for
  NVIDIA graphics cards (CUDA). On a laptop with an NVIDIA graphics card, the
  app writes a live summary during a recording. No computer without a usable
  NVIDIA graphics card has been tested.
- For summaries, you can select a built-in model, which runs on your
  computer, or a provider such as Anthropic, OpenAI, Groq or Ollama. With a
  hosted provider or a cloud model of Ollama, your transcripts go to that
  service. A hosted provider needs your own API key, and its use can cost
  money.
- The source code is not in this repository.

## Install

See the latest release: download the `.dmg` for macOS (about 115 MB) or the
`.exe` for Windows (about 963 MB). Do not download the other files: the
`.app.tar.gz` and `.json` files are for updates, and the source code archives
that GitHub adds do not contain the app. The first setup downloads three
models, about 5.0 GB in total.

The install guide and the known limitations are in the Traditional Chinese
part below.

## Report a problem

Use the report link in your invitation. You do not need an account. Only
the OptiVerse team reads the reports. If you lost the link, ask the person
who invited you.

Do not paste a recording, a transcript, a summary or meeting content into the
form. To send a screenshot or a file, leave a way to reach you in the last
question of the form, and we will contact you.

---

# OptiVerse Studio 測試版

這個 repository 提供 OptiVerse Studio 的測試版給受邀的測試者。

- 測試版沒有正式支援。請只用可以遺失的錄音測試。
- 測試版的名稱是 **OptiVerse Studio Staging**，有自己的錄音庫、模型與設定。日後的正式版不會開啟測試版的資料。
- 測試版沒有 Apple 或 Microsoft 的簽章。第一次開啟前，macOS 與 Windows 會顯示警告，步驟請參考下方的安裝說明。
- macOS: 只支援 Apple 晶片 (M1 或更新)。Windows: 64 位元，這個套件支援 NVIDIA 顯示卡 (CUDA)。在一台有 NVIDIA 顯示卡的筆電上，錄音時有即時摘要。沒有可用的 NVIDIA 顯示卡的電腦還沒有測試紀錄。
- 摘要可以選內建模型 (在您的電腦上執行)，也可以選 Anthropic、OpenAI、Groq 或 Ollama 等服務。選雲端服務或 Ollama 的雲端模型時，逐字稿會傳送到該服務。雲端服務需要您自己的 API 金鑰，使用時可能產生費用。
- 原始碼不在這個 repository。

## 安裝

請到最新的 release 下載: macOS 用 `.dmg` (約 115 MB)，Windows 用 `.exe` (約 963 MB)。其他檔案都不用下載: `.app.tar.gz` 和 `.json` 是 App 自動更新用的，Source code 是 GitHub 自動附上的，不是 App。第一次設定會下載三個模型，共約 5.0 GB。

### macOS (Apple 晶片)

1. 打開下載的 `.dmg`，把 **OptiVerse Studio Staging** 拖到 [應用程式] 資料夾。
2. 這個 App 沒有經過 Apple 公證，所以第一次開啟時 macOS 會擋下它，並顯示兩個按鈕。請按 [完成] (Done)。不要按 [丟到垃圾桶] (Move to Trash)，它會把 App 移到垃圾桶，您就要從 `.dmg` 再拖曳一次。
3. 到 [系統設定] > [隱私權與安全性]，按 [強制打開] (Open Anyway)。
4. 再開啟一次 App。如果 macOS 再問一次，請按 [強制打開] (Open Anyway)。macOS 會要求輸入這台 Mac 的密碼或使用 Touch ID。之後開啟 App 不會再出現這個畫面。
5. 第一次設定時，App 會要求麥克風與錄製系統音訊的權限，並下載三個模型: Parakeet v3 (670 MB)、Breeze ASR 25 (1.6 GB)、Unsloth 4B (2.7 GB)。錄中文 (台灣華語) 時，請在 [語音模型] 選 Breeze ASR 25。摘要可以選內建模型或雲端服務。
6. 之後的更新: [設定] > [關於] > [檢查更新]。

### Windows (64 位元)

下列畫面是在繁體中文的 Windows 11 與 Edge 上，安裝測試版時看到的。

1. 下載 `.exe` (約 963 MB)。Edge 會暫停下載，並說明這個檔案「不常下載」。請按下載項目旁的 [...]，選 [保留]。接著 Edge 會顯示「開啟之前，請確定您信任 ...」，發行者顯示「不明」。請按 [刪除] 旁的箭號，選 [仍要保留]。
2. 執行下載的檔案。這個檔案沒有 Microsoft 的程式碼簽章。如果 Windows 顯示「Windows 已保護您的電腦」，請按 [其他資訊]，再按 [仍要執行]。
3. 安裝精靈:
   1. 選擇語言 (English 或 中文(繁體))，按 [OK]。
   2. 按 [下一步(N)]。安裝位置預設為 `C:\Users\<使用者>\AppData\Local\OptiVerse Studio Staging`，約需 1.3 GB，不需要系統管理員權限。
   3. 按 [完成(F)]。[執行 OptiVerse Studio Staging] 與 [建立桌面捷徑] 預設都已勾選。
4. 第一次設定:
   1. 選擇顯示語言與外觀。
   2. 檢查麥克風。如果 Windows 不允許使用麥克風，App 會說明到 [設定] > [隱私權與安全性] > [麥克風] 開啟。錄製電腦播放的聲音不需要權限。
   3. App 會顯示找到的顯示卡。NVIDIA 驅動程式建議使用 576.57 或更新的版本。版本較舊時，App 會顯示「這張顯示卡目前可以使用，但建議將 NVIDIA 驅動程式更新為 576.57 或更新版本。」這個套件不會安裝驅動程式。
   4. 下載三個模型: Parakeet v3 (670 MB)、Breeze ASR 25 (1.6 GB)、Unsloth 4B (2.7 GB)。錄中文 (台灣華語) 時，請在 [語音模型] 選 Breeze ASR 25。
5. 之後的更新: [設定] > [關於] > [檢查更新]。Windows 上每次更新會下載完整的套件，約 963 MB。

如果警告畫面讓您無法繼續安裝或開啟 App，請使用邀請訊息中的連結回報。

### 第一次使用

- [詢問 OptiVerse Studio] 的搜尋需要另一個約 487 MB 的模型，第一次設定不會下載它。請在 [詢問 OptiVerse Studio] 頁面的 [知識索引] 按 [下載模型並建立索引]。下載前，提問無法從錄音中找到答案。

### 移除

- macOS: 刪除 [應用程式] 中的 **OptiVerse Studio Staging**。錄音庫與設定在 `~/Library/Application Support/com.optiverse-studio.staging`，刪除 App 不會刪除這個資料夾。
- Windows: 在 [設定] > [應用程式] 中解除安裝 **OptiVerse Studio Staging**。解除安裝程式有一個勾選方塊「同時刪除設定、錄音庫和已下載的模型」，預設沒有勾選。不勾選時，下列資料會留在電腦上:
  - `%APPDATA%\com.optiverse-studio.staging`: 錄音庫、模型、設定。
  - `%LOCALAPPDATA%\com.optiverse-studio.staging`: 錄音的音訊、記錄檔、WebView2 資料。
  - 登錄機碼 `HKCU\Software\OptiVerse Technology Ltd\OptiVerse Studio Staging`。

## 已知限制 (0.4.0-rc.11)

### 安裝與更新

- 沒有 Apple 公證，也沒有 Microsoft 的程式碼簽章 (見安裝說明)。
- macOS 只支援 Apple 晶片。
- Windows: 更新後大約 10 分鐘內如果強制結束 App，下次開啟會顯示「尚未確認資料庫的更新」。
- Windows: 錄音時按 [檢查更新] 會顯示「請先完成錄音。」錄音結束後，更新對話框仍顯示這句話。請關閉對話框，再按一次 [檢查更新]。
- Windows: App 的網頁元件 (WebView2) 會連線一次到 `edge.microsoft.com`。這個連線來自 Windows 的元件，不包含錄音內容。
- 模型檔案在磁碟上的檔名含有「Qwen」，App 裡顯示的名稱是 Unsloth。
- 測試版的資料不會帶到正式版。

### 錄音

- macOS: 系統詢問錄製系統音訊的權限時，如果還沒回答就開始錄音，App 會等候約 3 分鐘，再顯示「無法開始錄製」。請先回答系統的詢問，再開始錄音。
- Windows: 錄製系統音訊時，請不要把喇叭靜音，也不要把音量調到很低。Windows 錄到的系統音訊會跟著輸出音量變小; 音量是 0% 或靜音時，停頓後的句子開頭可能漏掉不到 1 秒。macOS 不受影響。
- Windows 上暫停再繼續的錄音，停止後顯示「這段錄音含有音訊缺口」的問題已經修正。如果仍看到這個訊息，請回報。

### 摘要

- 摘要的「待辦工作」(英文摘要是「Action Items」) 可能漏掉錄音裡說到的計畫，或只顯示負責人和期限，沒有工作內容 (例如「- owner: unspecified; due: before spring」)。這時首頁的 [待跟進] 也不會列出這項工作。請以摘要內容和逐字稿為準。按 [重新摘要] 時，同一段錄音可能得到相同的結果。

### 詢問 (Ask)

- 用英文問一段中文錄音的內容 (或反過來) 時，可能回答「not found in your recordings」(找不到)，即使錄音裡有答案。請用錄音的語言提問。
- 同一段對話裡先用中文、再用英文提問時，回答可能用中文，也可能回答找不到。再問一次，或用同一種語言提問。
- 回答可能把來源的說法寫得比原文多。例如來源說「核准了 12,000 美元的預算」，回答可能寫成「花費 12,000 美元」。重要的數字請點引用，看原文。
- 冷啟動後的第一個問題，在一台閒置的 Mac 上約需 25 到 29 秒。超過 60 秒時，App 會停止這次回答。
- [知識索引] 可能顯示「1 段錄音待處理」，但沒有任何工作在等待。這不影響搜尋。
- 回答比對話區高時，畫面會停在回答的結尾。請往上捲動，從頭閱讀。
- 從錄音頁開啟的 [詢問] 面板，在高度 680 的視窗裡看不到對話和輸入框。請把視窗拉高。
- 使用 Unsloth 0.8B 時，知識圖譜可能是空的。請改用較大的模型。

### 文件

- [重新分析版面] 會刪除這份文件已儲存的翻譯。之後要再翻譯一次。
- 表格中只有一個首字大寫單字的儲存格 (欄位名稱、星期、人名) 不會翻譯。
- 匯入的 Markdown 檔會顯示成一般的文字區塊，沒有標題和清單的樣式。
- 匯出的 PDF 再匯入時，逐字稿頁的「[mm:ss] Others」會被當成標題。
- 匯出的 PDF 再匯入時，被分頁切開的表格列會變成一個圖片區塊，不會翻譯 (文字仍然保留)。

### 匯入與匯出

- 匯入時，標題超過 255 個中文字會失敗，只顯示一般的錯誤訊息。請縮短標題。
- 匯入對話框對 8 到 16 秒的短檔案顯示「長度 約 1 分鐘」。
- 匯出檔案的固定文字 (標題、欄位名稱) 使用介面語言，不是錄音的語言。

### 前一個測試版的限制 (還沒在 0.4.0-rc.11 重新檢查)

- 錄音庫有 1,000 筆錄音時，Windows 上開啟需要約 54 秒。
- 摘要中的連結: 在 Windows 上點擊沒有反應，編輯器的連結欄位也無法建立連結。
- 還原一筆中斷的錄音後，音訊可以播放，但狀態仍顯示遺失。
- 刪除一筆錄音的音訊後，App 會說儲存位置無法使用。

## 回報問題

請使用邀請訊息中的回報連結。不需要任何帳號。只有 OptiVerse 團隊會看到回報內容。找不到連結時，請詢問邀請您的人。

請不要在表單貼上錄音、逐字稿、摘要或會議內容。要傳送螢幕截圖或檔案，請在表單最後一題留下聯絡方式，我們會與您聯絡。
