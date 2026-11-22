# PHP／Laravel 提問與易混淆觀念 07

> 整理日期：2026-11-22。範圍：[[07.AI]] 的 AI 大事記、Word 文件、Artisan 程式審查。產品 AI、JSON 字串與前後端分工的問答另接在 [[PHP-Laravel-提問與易混淆觀念06]]；本份不重教已會的基礎。

## 1. AI 大事記的輸入與 JSON 格式

| 問題／原理解 | 正確觀念 |
| --- | --- |
| Controller 如何處理 keyword 和 list？ | index 從 $req->keyword 取關鍵字；有值才呼叫 search，將回傳清單放 $list；compact 把 keyword 和 list 交給 View。 |
| 提示詞的 {"events":[{"year":2026,"title":"標題","content":"內容"}]} 是什麼？ | 最外層物件內的 events 是清單；清單每個物件代表一筆事件。範例示範一筆結構，前文要求 10 筆；2026 和文字是示例值。 |
| PHP 字串裡為什麼有 \"？ | 外層已用雙引號，內部引號用反斜線跳脫，避免誤判字串結束。AI 收到的 JSON 示例不包含這個跳脫用反斜線。 |
| 為何讀 $data["events"]？ | json_decode($content, true) 轉成 PHP 陣列後，取出與提示詞約定的 events 清單。鍵改名時，讀取處也要配合。 |
| $list=[] 放 if 裡也行？是防止保留上次結果？ | 不是。每次請求重新執行 index，區域變數不自動保留。沒有關鍵字會跳過 if，若只在裡面宣告 list，後面的 compact 就無法取得它。先設 [] 是讓兩條流程都有合理的值。 |
| 有關鍵字但 AI 沒結果，if 就不執行嗎？ | if 判斷關鍵字，不判斷結果。有 keyword 就執行 search；search 回 [] 時，仍會把 [] 指定給 list。 |

這裡 GET 表單會帶著 keyword 重新請求頁面。不同於昨天 AJAX，回來的是整個 Blade 頁面，不是 JavaScript 的 success 接資料。

## 2. Word：產生、下載與刪除

| 問題 | 正確觀念 |
| --- | --- |
| 一定要手動輸入 /ai/word？ | 不用。點指向 /ai/word 的 a 連結也會發相同 GET 請求，執行 word()。 |
| storage_path 指定存 storage，download 又指定同個路徑，為何仍下載到「下載」？ | save 的 path 是伺服器存檔目的地；download 的 path 是伺服器讀檔來源，不是瀏覽器的儲存目的地。瀏覽器收到附件後才依自身設定儲存。 |
| 伺服器暫存檔是指哪個？ | 本例是 storage/app/ai_doc.docx。 |
| 老師版本是否完全不在 storage 建檔？ | 會。先 save 建檔，再 download 傳送，最後 deleteFileAfterSend 刪除伺服器那份。不是「沒產生」，是暫時存在。 |
| 刪掉暫存檔後，使用者下載的檔案也會消失？ | 不會。兩份在不同位置；將來部署時，一份在遠端伺服器，一份在使用者電腦。 |
| 我的需求只是 storage 能看到 docx，不要下載，怎麼做？ | 保留 save($path)，將下載那行換成回傳完成文字。不執行 download，也不設定傳送後刪除；不是修改 download 的路徑參數。 |
| storage_path 的根目錄是 storage？ | 預設是專案的 storage 目錄；傳 app/ai_doc.docx 就組成其下完整路徑。這個函式本身不建立文件。 |
| 沒有 save，download 會自動產生 Word？ | 不會。PHPWord save 才實際輸出檔案，download 只讀取已存在的檔案傳送。 |

### 原版與個人選項

| 版本 | 最後一步 | 結果 |
| --- | --- | --- |
| 老師下載版 | return response()->download($path)->deleteFileAfterSend(true); | 送給使用者下載，刪除伺服器端那份 |
| 只存 storage | return "Word 已產生，請到 storage/app/ai_doc.docx 查看"; | 回覆完成文字，保留伺服器檔案 |

兩者都在之前先呼叫 save。範例固定同一檔名，重複執行會覆蓋，不會累積每次版本。

## 3. Word 的文件、分節與段落

| 問題 | 正確觀念 |
| --- | --- |
| $section = $word->addSection() 是把建立功能交給 section？ | 不是。先在文件建立分節，再把新分節物件交給 $section 指向。 |
| 每次用 $section->... 都會新增分節？ | 不會，都是操作同一個分節。只有再次執行 addSection 才新增。 |
| 為什麼不是 $word->addTitle("AI 說明文件", 1)？ | 老師這個 addTitle 的用法是操作分節，把標題放到指定分節。$word 管整份文件，$section 管這個分節的內容；不要把方法接收者任意交換。 |
| 明明很多段落，為什麼只有一節？ | 段落是文字內容；分節是共用版面設定的區域，例如紙張方向或邊界。一節可包含很多段，也可跨很多頁。 |
| 迴圈拆出十行，有幾個分節？ | addSection 只呼叫一次，所以一個分節，addText 執行十次加入多段。 |
| addTitle(..., 1) 的 1？ | 標題層級 1，不是頁碼、字級，也不是保證最大字體。 |
| explode 和 foreach 為何這樣接？ | explode 按換行將 AI 文字切成陣列，foreach 每輪取一行，再由 addText 加進同一分節。 |
| name、size 是什麼？ | addText 的字體樣式陣列，本例指定標楷體、12 點。 |
| createWriter 與 save？ | createWriter 根據文件物件及 Word2007 格式建立輸出器，save 才把 .docx 寫到完整路徑。 |

### 本輪環境問題

Class "ZipArchive" not found 出現在寫檔行，表示執行 PHP 未載入所需 ZIP 擴充。核對 php --ini、啟用 extension=zip、重啟開發伺服器，再用 class_exists('ZipArchive') 檢查。這與是否成功呼叫 AI 是不同階段。

## 4. Artisan 程式審查：讀哪個檔案？

| 問題／概念 | 釐清 |
| --- | --- |
| handle 的順序？ | 找指定資料夾的檔案 → foreach → 略過非 PHP → 顯示檔名 → 讀原始碼 → 交給 AI → 累積並寫報告。 |
| 檔案清單是否就是原始碼？ | 不是。allFiles 取得檔案資訊物件；File::get 才讀內容字串。 |
| $files 和 $file？ | 前者整份檔案清單；後者目前這一輪的單一檔案物件。 |
| info("檢查中：" . 檔名) 的 .？ | PHP 字串串接；把固定文字和檔名接在一起。 |
| 為什麼用 getRealPath 讀，不用相對路徑？ | getRelativePathname 是相對本次搜尋資料夾的路徑，可能只有 Product.php；直接讀這個名稱時會依工作目錄找，不保證指向搜尋資料夾。完整路徑可明確定位。 |
| 相對路徑完全不能讀？ | 可以，但要搭配正確基準位置。老師直接用完整路徑，省去再拼接。 |
| 兩個 PHP、一個 TXT，File::get 執行幾次？ | 兩次；TXT 在前面被 continue 跳過。 |
| $code 每輪保留前一檔嗎？ | 每輪指定為目前檔案的文字；AI 呼叫放在迴圈內，才會逐檔處理。 |
| $report .= 和 = 差別？ | .= 在既有字串後串接；單用 = 會替換掉前面的報告，最後可能只剩最後一份。 |
| File::put 有沒有修改 PHP 原檔？ | 沒有。本例寫入的是 storage/app/code_review.md，原始碼只被讀取。 |

## 5. AI 訊息角色與換行

| 問題 | 釐清 |
| --- | --- |
| messages 為何分 system、user？名稱固定嗎？ | 這是 API 角色名稱；本例 system 放共用審查規則，user 放這次檔名和程式碼。content 文字可改，角色名稱不能任意自取。 |
| 每次都必須兩個角色？ | 不必。先前 suggest 只用 user；這次拆開規則和每次不同的資料。 |
| 要改成英文回答，改哪裡？ | 改 system 的 content，不用為了回答語言改動被檢查原始碼。 |
| \n\n 是否換行兩次？ | 是，通常形成一個空白行，分隔提示文字、程式碼或 Markdown 標題與內文；不是呼叫 AI 必需的特殊語法。 |

## 6. 完成狀態

- [x] AI 查詢頁與事件結果顯示成功。
- [x] Word 各段程式、伺服器存檔與瀏覽器下載的差別已理解。
- [x] Artisan 讀取檔案測試成功。
- [x] AI 審查報告包含各檔結果，且原 PHP 檔未被自動修改，已驗收成功。
