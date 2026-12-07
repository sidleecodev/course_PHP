# PHP／Laravel 提問與易混淆觀念 06

> 更新：2026-12-07。保留先前問答；第 16 節新增中圖更新。前台問答見 [[PHP-Laravel-提問與易混淆觀念09]]；API／Vue 見 [[PHP-Laravel-提問與易混淆觀念10]]。
> 範圍：[[06.產品]]。整理前一輪第 4 天保留的產品問答，以及這次的後臺分類列表與圖片、規格關聯練習。

## 1. 從網址追到畫面

| 問答 | 釐清 |
| --- | --- |
| `product.php` 有路由，但 `web.php` 漏了 `include`，會執行 `list()` 嗎？ | 不會。沒有其他路由接住時會得到 404。路由檔必須先被載入，Laravel 才知道這個網址要執行哪個方法；回傳哪個 Blade 是 Controller 決定的。 |
| 側欄寫對了，登出後直接貼網址能看到列表嗎？ | 不會。路由群組的 `manager` Middleware 先檢查登入；未登入會導回 `/admin`，不會執行 `list()`。側欄連結和高亮都不負責驗證權限。 |
| 列表正常，是否代表新增、修改、刪除都完成？ | 不代表。分類頁只執行 `ProductType::get()` 並顯示結果。按鈕、路由、對應的 Controller 方法都接好，該操作才有實作可以驗收。 |

## 2. 改共用名稱，還是改某一筆產品？

| 問答 | 釐清 |
| --- | --- |
| 兩筆產品的 `type_id` 都是 3，改類別 3 的 `title` 會怎樣？ | 兩筆產品看到的類別名稱都會跟著變，`type_id` 仍是 3。要還原名稱，只改回那筆類別的 `title`。 |
| 只想讓一個產品從 NEW 換成 HOT，要改哪裡？ | 改這筆產品的 `label_id`，改成 HOT 的編號。如果把標籤表的 NEW 改名，所有引用那筆標籤的產品都會受影響。 |

## 3. 圖片編號與產品編號

| 問答 | 釐清 |
| --- | --- |
| 替第 7 號產品加圖片，要在哪張表新增？ | 在 `product_photo` 新增一筆，`productId` 填 7。圖片自己的 `id` 辨識的是這一張圖。 |
| 產品有多張圖片，只想換其中一張，用 `productId` 或 `createTime` 可以嗎？ | `productId` 會找到同一產品的多張圖；建立時間可能重複，可輔助辨認。確認圖片後，用圖片自己的 `id` 鎖定那筆，再更新 `photo`。如果仍屬於同一產品，`productId` 保留。 |
| `hasMany()` 把第二個參數 `productId` 錯寫成 `id`，會比對哪裡？ | 第三個參數是產品表的 `id`，提供值 7；第二個參數才決定去圖片表查哪個欄位。正確查 `product_photo.productId = 7`；寫錯會查 `product_photo.id = 7`。 |
| 某張圖片 `id = 7`、`productId = 3`，寫錯後會怎樣？ | 資料庫裡它仍屬於第 3 號產品，但錯誤的關聯可能把它查成第 7 號產品的圖片。查錯不等於資料歸屬被改掉。 |
| 第 7 號產品應該有圖片，但 `$product->photos` 是空集合，先查哪裡？ | 先在 `product_photo` 查 `productId = 7`。若資料存在，再核對 `photos()` 的第二個參數是否為 `productId`。規格同理，改查 `product_spec`。 |

值得練熟的是兩條查找路徑：**頁面不通時，從網址追到路由、Middleware、Controller、Model 和 Blade；關聯查錯時，先確認手上的 ID 代表誰，再確認拿它去比對哪張表的哪個欄位。**


## 4. 分類、標籤 CRUD：這輪問答

| 問題或回答中的混淆 | 正確理解 |
| --- | --- |
| 輸入框改成 `name="category"`，Controller 還讀 `$req->title`？ | 接不到那個值作為 `title`。可以把 name 改回 title，或改後端讀 category；兩邊要一致，Model 寫入欄位仍是 title。 |
| update 裡把 find 改成 new，只是建立新物件嗎？ | 是，但後面仍用 `update()` 時，不會更新原資料，也不會因此自動新增。`new` 配 `save()` 才會嘗試新增。 |
| 刪分類前要查產品哪個欄位？ | 查 `product.type_id` 是否仍有該分類編號。產品不會自動轉到其他類別。 |
| `$label->label = $req->label` 的兩邊？ | 左邊是 Model 的 label 欄位；右邊讀表單 name 為 label 的值。`save()` 或 `update()` 才寫入資料庫。 |
| 修改頁錯用 `$label->title`，輸入框空白代表資料被清空嗎？ | 不代表。只是沒有正確帶入值，載入修改頁還沒更新資料。應改成 `$label->label`。 |
| doDelete 的 id 決定用哪個 Controller 嗎？ | 不是。第三個參數 url 經路由決定 Controller；id 指定該處理方法要找哪筆。分類與標籤可能都有 id=7。 |
| 標籤按鈕誤傳分類刪除網址？ | 會交給分類 Controller，嘗試刪除同編號的分類。必須核對網址與編號兩者。 |

## 5. get、with 與分頁

| 寫法 | 接收的名稱 | 結果 |
| --- | --- | --- |
| `Product::get(["product_no", "product_name"])` | product 表的欄位名 | 取產品編號與名稱 |
| `Product::with(["types", "labels", "photos"])->get()` | Product 裡的關聯方法名 | 取產品，預載分類、標籤、圖片 |
| `Product::with(["types", "labels", "photos"])->orderByDesc("id")->paginate(10)` | 關聯名、排序欄位與每頁筆數 | 產品 id 由大到小，每頁最多 10 筆 |

「為什麼不用 `Product::get(["types", "labels", "photos"])`？」因為這三個是關聯名稱，不是 product 表的欄位。with 預載關聯資料；get 或 paginate 才執行主查詢。老師最後使用 paginate，就不再接 get。

## 6. firstPhoto() 已取第一張，為什麼還要 ->photo？

假設目前產品 id=7，第一筆圖片資料如下：

| 圖片 id | productId | photo |
| --- | --- | --- |
| 20 | 7 | ball.jpg |

| 程式 | 取得什麼 |
| --- | --- |
| `$data` | 目前產品的 Model 物件 |
| `$data->firstPhoto()` | 圖片 20 的整筆 Model 物件 |
| `$data->firstPhoto()->photo` | 物件的 photo 欄位值：ball.jpg |
| `/product/S/ball.jpg` | 組成瀏覽器要載入的圖片網址 |

沒有圖片時，firstPhoto() 回傳 null；**取得 null 本身不是錯誤，接著讀取 ->photo 才會報錯**。所以模板先用 @if 判斷；無圖時改顯示預設圖示。

本輪已驗收分類／標籤 CRUD，以及產品列表的名稱、分類、標籤和有圖／無圖。產品列表尚未接好的項目與產品本身 CRUD 留待老師續課。


## 7. 產品新增、fill 與 AI 建議（本輪兩天新增）

| 你的問題／混淆 | 釐清 |
| --- | --- |
| 為何把老師 store 的提示與轉址改掉？ | 曾為驗收暫時改成回產品列表；最後依你要求保留老師目的地與訊息，只修正 list 和 id 之間少掉的 /。當時圖片管理尚空白；本次已完成 list/store/delete，見 [[06.產品]]。 |
| 沒有 save 會存嗎？ | 不會。fill 只改 PHP 產品物件，save 才寫資料庫。 |
| fill 是讀資料庫欄位填入嗎？ | 不是。右邊 $req 讀這次送來的表單值，左邊 $product 是要填入的產品物件。 |
| 為什麼不直接寫在 store？ | 可以，功能相同。抽出 fill 讓新增和未來修改能共用填值邏輯。 |
| fill 為什麼要兩個欄位？ | 是兩個參數：Product $product 是填到誰，Request $req 是資料從哪裡來。能填多個欄位，不是只處理兩欄。 |
| 按 AI 建議會呼叫哪個 doAI？ | 先執行 JavaScript doAI，再由 AJAX 送網址，路由才交給 Controller doAI；同名不會自動連接。 |
| suggest 接收三個值，卻只回兩個值？ | 產品名稱是參考資料；本功能只建議 title 和 content。$result 只接回傳結果，不需要再含 product_name。 |
| 按套用是否改了資料庫？ | 沒有，只改輸入框；最後送出並 save 才儲存。 |
| return 和 response() 的差別？ | return 結束目前函式並交回結果；response()->json($result) 是建立送給 AJAX 的 JSON 回應。 |
| 誰發起 AJAX，誰接收回應？ | 瀏覽器執行 $.ajax 發起；Laravel 回應後，由 success 的參數 msg 接住。 |

### 兩種箭頭不是同一件事

| 寫法 | 用途 |
| --- | --- |
| $req->title、$product->save() | -> 存取物件屬性或呼叫方法 |
| ["title" => $req->title] | => 在陣列設定鍵和值；右邊同時用 -> 取值 |

## 8. JavaScript：按鈕、回應與套用

| 問題 | 釐清 |
| --- | --- |
| .html 載入圖示會改哪裡？ | 替換按鈕內部圖示與文字為「旋轉圖示＋AI 思考中…」；id、class、onclick 保留。disabled 由 .prop() 設定。 |
| msg 是什麼？為什麼要有它？ | success 的參數，接住後端回傳資料。名稱可自訂；msg.title、msg.content、msg.error 是讀回應的鍵。 |
| error 對應 Controller 哪裡？ | 對應回傳陣列的 "error" 鍵；suggest 也能回同名錯誤。HTTP 成功收到資料，不代表 AI 建議一定成功。 |
| return 能換 continue 或 break？ | 不行。這裡 return 結束 success 函式；continue 跳下一輪迴圈，break 跳出迴圈或 switch。 |
| return 後 complete 還會執行嗎？ | 會。return 結束 success；complete 是 jQuery 後續的完成回呼，不論請求成功或失敗都恢復按鈕。 |
| 後端改成 "message"，前端還讀 msg.error？ | 名稱對不上，就讀不到該欄。必須同時調整。保留老師 error 版本即可。 |
| .text() 和 .val()？ | .text() 讀寫元素的文字內容；.val() 讀寫 input、textarea 等表單目前值。兩者括號空白是讀取，傳入值是設定。 |
| useAI(msg) 的 msg 和 success(msg) 相同？ | 不是同一個參數；前者接按鈕傳入的 "title"/"content"，後者接後端回應，只是同名。 |

## 9. API 回應與 JSON

| 問題 | 釐清 |
| --- | --- |
| choices.0.message.content 是否取第一組回覆？ | 是從整份 API 回應找到 choices 陣列第一個選項，再取 message 內的 content 文字。不是整份 API 回應，也不是直接取得建議內容欄位。 |
| $text 長得像 JSON，能直接 $text["title"] 嗎？ | 不行。它仍是字串。先 json_decode($text, true) 轉成 PHP 陣列，才用 $data["title"]。 |
| 兩個 content？ | message.content 是整段 AI 回覆字串；解析後 $data["content"] 才是那段 JSON 裡的產品介紹。 |
| 誰呼叫外部 AI？金鑰放哪？ | Laravel 後端呼叫；金鑰留在 .env，不放 JavaScript。 |

## 10. 本輪除錯紀錄（事實與推論分開）

| 觀察 | 能確定什麼 |
| --- | --- |
| 出現 AI 呼叫失敗(401) | 當時外部驗證失敗；後續讀到金鑰為 true，不代表金鑰有效、完整或一定是最新那把。 |
| 學校建立的金鑰可在家用嗎？ | 換電腦本身不能判定金鑰失效；仍要確認供應商權限與有效性。 |
| Network Response 有大量程式碼 | 附件是 dd 的 HTML／JS 除錯輸出，尾端實際顯示有讀到金鑰 true，不是沒收到資料。 |
| 換金鑰、重啟後仍失敗，後來移除 dd 恢復 | 已確認 dd 中斷並改變回應會影響 AJAX；但不能據此斷言它就是先前 Groq 401 的唯一原因。 |
| 重啟後仍登入 | 不表示沒重啟；Session 未必因重啟開發伺服器而清除。 |

查金鑰只檢查是否存在，不印值；暫時的 dd 使用完要移除。原請求金鑰及附件的真實金鑰不納入筆記。


## 11. 規格查詢、產品清單與物件

| 問題／回答 | 釐清 |
| --- | --- |
| getSpec 為什麼不用 find？ | find(7) 找 product_spec 主鍵 id=7 的單筆規格；where("productId",7)->get() 找產品7的所有規格，兩個編號指不同東西。 |
| 為什麼額外寫 getSpec / getList？ | 老師自訂方法包住查詢，方便重用、命名與集中修改。不是 Laravel 規定；簡單查詢也能直接寫在 Controller。 |
| getList 一般方法為何先 new？ | 未宣告 static，需透過物件呼叫。new ProductPhoto 建立 PHP 物件，getList 只查詢，沒有 save，不會多資料庫紀錄。 |
| ProductType::get 的 types 與 Product::with 的 list？ | types 是所有類別，供下拉選單；list 是當頁最多10筆產品及預載的 types/labels/photos 關聯，附帶分頁資訊。with 不篩產品，也不是只選這三個欄位。 |
| Product::find($req->productId) 做什麼？ | 從 product 表依主鍵找現有產品，交給新增表單顯示名稱、填產品編號。 |
| new ProductSpec 做什麼？ | 在 PHP 準備新的規格物件，填 productId/title/content 後 save 才新增資料庫紀錄。 |
| 新增的網址沒有產品編號，後端怎麼知道？ | hidden name="productId" 決定傳送名稱，value 決定產品編號值；store 用 req->productId 讀，並非 req->id，也不是自動加到網址。 |
| 修改為什麼 find 而非 new？ | 要取得既有的那筆規格，再更新；new 不會自動連到原紀錄。 |
| 只用 JS remove，重整後會如何？ | 會再出現。移除當前 HTML 不影響資料庫，重整又會查出原資料。 |

## 12. 圖片網址與 Lightbox

以 productId=7、圖片 photo=cup.jpg 為例：

| 程式／現象 | 意思 |
| --- | --- |
| 圖片列表的 data | 一筆 ProductPhoto 物件；product 是一筆 Product 物件 |
| data->small() | 組出 /product/S/cup.jpg，讓 img 顯示縮圖 |
| data->big() | 組出 /product/cup.jpg，給 a 的 href 開原圖 |
| data-lightbox="保溫杯" | 相同值的連結成一組，可在 Lightbox 切換；是 HTML 屬性，不是 CSS class |
| data-title="保溫杯" | 彈窗的圖片說明 |
| 點圖跳圖片網址 | href 有效，但 Lightbox 未成功接手。核對檔案、jQuery 先於 Lightbox；本次修復成功，未鎖定唯一原因。 |
| big / small 是否產圖？ | 不會，只回傳網址。原圖與縮圖要由 ImageService 實際儲存。 |

## 13. 上傳欄位、files 與錯誤訊息

| 問題 | 釐清 |
| --- | --- |
| multiple 與 photo[]？ | multiple 允許一次選多個；name="photo[]" 將檔案以陣列形式送後端，兩者用途不同。 |
| file 是什麼？ | JS 的 file 代表 id=photos 那個「選擇檔案」欄位，不是單一圖片；沒選檔時欄位仍存在。名稱是自訂。 |
| files 哪裡來？ | 瀏覽器提供的欄位屬性，FileList 包含使用者選取的檔案。files[0] 第一個，length 是數量。 |
| 老師 [$i] 為何不行？ | 宣告的是 let i，必須用 files[i]。JS 可命名 $i，但它與 i 是不同變數；PHP 才要求變數前有 $。 |
| size 與 name？ | File 的屬性。size 讀 byte 大小，name 讀檔名；不會自己顯示畫面，需用 html 等寫入。 |
| return false / true？ | 表示檢查失敗／通過並結束函式；目前 onchange="checkFile()" 沒用回傳值控制送出。清空靠 .val("")，false 本身不是自動擋上傳。 |
| errors 區塊防什麼錯？ | 它顯示後端驗證訊息，不自行驗證，也不顯示所有程式例外。老師 store 沒寫驗證時，不會自動產生圖片大小／格式錯誤。 |
| errors 哪裡來？ | Laravel web Middleware 將 Session 錯誤提供給 View，不用 compact。通常沒有驗證錯誤時也有這個空物件。 |
| any / all / err？ | any 判斷有沒有錯，all 回傳全部訊息陣列；err 是 foreach 每輪訊息，名稱自取。 |
| 超過5MB測試？ | 使用者明確要求跳過，不能記為已測試通過。前端 accept 與大小檢查不代替後端驗證。 |

## 14. ImageService、GD 與存檔

| 問題／混淆 | 釐清 |
| --- | --- |
| 沒有 GD 是什麼？ | PHP 未安裝或未啟用圖片處理擴充。function_exists 檢查需要的函式；本次為 true。老師缺 GD 時 copy 原圖，不會真的縮小。 |
| saveWithThumb 的 file 和 JS file 相同？ | 不是。PHP $file 是收到的 UploadedFile 物件；JS file 是瀏覽器選檔欄位。 |
| 呼叫 makeThumb 實際做什麼？ | 依位置傳原圖完整路徑、縮圖完整路徑、目標寬度，執行縮圖程式，完成後回到 saveWithThumb 下一行。 |
| dest 是什麼？ | 自訂的目的地參數，裝縮圖完整硬碟路徑與檔名，不是圖片本身。src 是來源路徑。 |
| thumb 是檔案了嗎？ | 建畫布與 resample 後，它代表記憶體中的圖片，還沒寫硬碟。imagejpeg 才輸出 JPEG 檔。 |
| imagejpeg($thumb,$dest,85)？ | 將記憶體圖片以品質85寫入 dest 路徑；85 不是尺寸。不是 Model save，也不寫資料庫。 |
| 寬800高600縮寬80？ | 新高度600×80÷800=60，結果80×60，原圖保留。原圖夠小時直接 copy，不放大。 |
| HTML width=80 與真的縮圖？ | HTML 只改顯示尺寸，仍下載原始檔；縮圖通常更小，可減少傳輸量、改善列表載入。 |
| 已存圖片，但沒 save 資料庫會顯示嗎？ | 這個列表不會自動掃硬碟。它查 product_photo，所以缺紀錄就不會顯示新圖。 |
| new 為何放 foreach 裡？ | 每張圖建立一個新的 Model，分別 save 一筆；不是只改同一筆圖片紀錄。 |

## 15. 刪除：硬碟、資料庫與畫面

| 問題 | 釐清 |
| --- | --- |
| ProductPhoto::path 與 public_path(...)？ | 前者只有 product 相對路徑；後者得到專案/public/product 完整硬碟路徑，避免依賴 PHP 工作目錄。 |
| 相對路徑一定錯？ | 不一定。工作目錄在 public 時可能正確；在專案根目錄時會查成專案/product，找不到真正圖片。 |
| is_file / unlink / delete？ | is_file 檢查硬碟檔案，unlink 刪硬碟檔；Model delete 刪資料庫紀錄。前端 remove 刪當前 HTML。 |
| 只 delete 不 unlink？ | 列表少掉紀錄，硬碟原圖和縮圖仍在，占用空間；資料庫刪除不自動刪這兩個檔案。 |
| 為什麼刪圖片傳圖片 id？ | 一個產品多張圖，productId 無法唯一指定某張；圖片 id 才鎖定這筆紀錄。 |

### 本次實測結果

規格 CRUD、多圖上傳、原圖與縮圖檔、Lightbox、圖片刪除（畫面／硬碟／資料庫）均經使用者確認成功。5MB 測試跳過。產品本身修改刪除與額外未教驗證不算完成。


## 16. 本次新增：原圖、中圖、小圖

定位：老師「06.產品(6).txt」；`app/Models/Product/ProductPhoto.php` 的 big/middle/small，`app/Services/ImageService.php` 的 saveWithThumb，以及 ProductPhotoController 的 store/delete。

| 問答／容易混淆的地方 | 正確理解 |
| --- | --- |
| big、middle、small 各自做什麼？ | 只組成圖片網址；big 是 `/product/檔名`，middle 是 `/product/M/檔名`，small 是 `/product/S/檔名`。不會自行產圖。 |
| 為什麼列表要加中圖？ | 80 像素小圖放大到產品卡片可能模糊；300 像素中圖通常能兼顧清晰度與檔案大小。 |
| store 傳 300、80 是什麼？ | 新版 `saveWithThumb($file, $folder, $middle=300, $small=80)`：第三個參數中圖寬度，第四個小圖寬度。不是品質或檔案大小。 |
| 舊圖片會自動增加中圖嗎？ | 不會。更新後的上傳流程才產生中圖；舊圖只有原圖、小圖時，直接改讀 middle 可能破圖。 |
| 原圖寬度小於目標值？ | 老師的 makeThumb 直接複製，不放大。目標300不是保證每張原本更小的圖片都變300。 |
| 刪除圖片時新增了什麼？ | 除了原圖、S 小圖，還要 unlink M 中圖，再刪資料庫紀錄。保留前次 public_path 定位硬碟的修正。 |

### 老師新增與本次修正

| 標示 | 內容 |
| --- | --- |
| 老師新增 | middle()、M 資料夾、中小圖兩個寬度參數、兩次 makeThumb，以及刪除 M 圖檔。 |
| 修正錯誤 | Controller 內的 `{{-- 新增一個參數300 --}}` 是 Blade 註解；改用 PHP `// 新增中圖寬度300`。 |
| 實測 | 新上傳圖片的原圖、M、S 檔案存在；使用者確認中圖300、小圖80，均成功。 |

本節不新增舊圖批次重製功能；本次也未重新驗收刪中圖，不能將程式已加入等同於該項已測試。
