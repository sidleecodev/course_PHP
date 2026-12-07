# PHP／Laravel 提問與易混淆觀念 09：前台產品

> 更新：2026-12-07。依老師「09.前台產品.txt」及本次實際問答整理，適合 Obsidian。
> 中圖問答見 [[PHP-Laravel-提問與易混淆觀念06]]；API／Vue 問答見 [[PHP-Laravel-提問與易混淆觀念10]]。
> 定位一律使用「筆記 → 專案檔案 → 方法／區塊」，不列行號。

## 1. 閱讀標示與範圍

| 標示 | 意思 |
| --- | --- |
| 老師原寫法 | 原筆記已提供的內容 |
| 修正錯誤 | 修正拼字、欄位、路徑或程式結構，不冒充老師原碼 |
| 額外補強／示例 | 助手補充，須與老師進度分開，不當作老師已教的功能 |

購物車不在本次範圍，不修改、不測試、不列為已完成。

## 2. 分類參數與資料表欄位

定位：`09.前台產品.txt` → `routes/web.php` 的 products 路由，以及 `app/Http/Controllers/Front/ProductController.php` 的 list()。

老師路由 `products/{typeId?}` 收到 `/products/3` 時，`$req->typeId` 是3。正確的查詢為：

```php
// 修正錯誤：右邊改讀路由／表單的 typeId
if (!empty($req->typeId)) {
    $sql->where("type_id", $req->typeId);
}
```

| 名稱 | 來自哪裡 | 用途 |
| --- | --- | --- |
| typeId | 網址路由或表單的參數 | 使用者選的類別編號 |
| type_id | product 資料表欄位 | 查詢要比對哪個欄位 |
| product.id | 產品主鍵 | 找某一筆產品，不是找整個分類 |

你回答「找 type_id=3」正確。左右名稱不必相同，但各自要符合來源。老師原碼判斷 req->typeId，查詢卻讀 req->type_id，需要修正。

## 3. 分類與關鍵字如何同時成立

定位：同一 Controller → list() →「如果有在搜尋輸入關鍵字」區塊。

```php
// 老師邏輯；修正 porduct_name 拼字為 product_name
if (!empty($req->keyword)) {
    $sql->where(function ($q) use ($req) {
        $q->where("product_no", "like", "%" . $req->keyword . "%")
          ->orWhere("product_name", "like", "%" . $req->keyword . "%")
          ->orWhere("title", "like", "%" . $req->keyword . "%");
    });
}
```

| 問答 | 釐清 |
| --- | --- |
| `%保溫%` 是什麼？ | 搭配 like，欄位只要包含「保溫」就符合，前後可有其他文字。 |
| orWhere？ | 產品編號、名稱、標題任一欄符合即可。 |
| 為什麼 where 裡再放函式？ | 把三個 OR 包成一組，整體是「類別3 AND（編號符合 OR 名稱符合 OR 標題符合）」。 |
| q 是什麼？ | 括號內這組查詢的查詢物件，變數名稱可自訂。 |
| use ($req)？ | 讓這個函式取得外面的 req，與檔案上方引入類別的 use 不同。 |
| 類別5也有「保溫」會出現嗎？ | 選類別3時不會，必須同時符合分類與關鍵字分組條件。 |

補正筆記註解：OR 分組主要保留條件邏輯，參數綁定才是避免直接拼接輸入進 SQL 的關鍵；括號內不再重寫第二個 WHERE。

## 4. sql、list、paginate 與 links

定位：Controller 的 list()；View `resources/views/front/product/list.blade.php` 底下的分頁區塊。

```php
// 老師原寫法
$sql = Product::with(["types", "labels", "photos"]);
// 中間逐步加入分類、關鍵字條件
$list = $sql->paginate(12)->withQueryString();
```

```blade
{{ $list->links() }}
```

| 寫法 | 作用 |
| --- | --- |
| sql | 尚未取得產品結果的查詢物件，逐步加入條件 |
| paginate(12) | 執行查詢，依 page 取目前頁面最多12筆產品，也提供總筆數等分頁資訊 |
| list | 接住分頁結果，不是只包含產品陣列 |
| withQueryString() | 讓產生的分頁網址保留目前的查詢字串參數 |
| links() | 根據分頁資訊產生上一頁、頁碼、下一頁等 HTML 連結，不負責查產品 |

### 按第二頁實際發生什麼

以目前網址 `/products?typeId=3&keyword=保溫` 為例：

| 順序 | 事件 |
| --- | --- |
| 1 | links 產生含 `typeId=3&keyword=保溫&page=2` 的第二頁連結 |
| 2 | 點連結，瀏覽器發出新請求 |
| 3 | 路由再次執行 list()，重新讀取 req 的條件 |
| 4 | paginate 依 page=2 查第二頁 |
| 5 | Blade 重新顯示產品與頁碼 |

不是第一次先把全部產品放到瀏覽器，再切換顯示。

| 你的疑問／曾混淆的地方 | 正確理解 |
| --- | --- |
| 要檢查保留的是 list 嗎？ | 要檢查網址中的 keyword（以及 typeId）；list 是後端變數，不是網址參數。 |
| 沒 keyword，後端還知道搜尋「保溫」嗎？ | 這份程式不知道，因為新請求沒有提供該條件。 |
| 在第二頁輸入新搜尋，還執行 list()？ | 會。表單 GET action=/products，再發出新請求。 |
| 新搜尋仍在第二頁嗎？ | 老師表單未帶 page，action 也不含 page=2，因此從第一頁開始。 |
| withQueryString 保留上一個 list？ | 不是，它保留網址參數；每次請求重新建立變數與查詢。 |

## 5. 詳情頁如何找到產品

定位：列表 View 的產品卡片連結 → web.php 詳情路由 → ProductController::detail() → `front/product/detail.blade.php`。

```blade
<a href="/products/detail/{{ $data->id }}" class="product-card">
```

```php
Route::get("products/detail/{productId}", [ProductController::class, "detail"]);

public function detail(Request $req)
{
    $product = Product::with(["types", "labels", "photos"])
        ->findOrFail($req->productId);
    return view("front.product.detail", compact("product"));
}
```

| 問答 | 釐清 |
| --- | --- |
| /products/detail/7 裡7是誰？ | 產品自己的 id，對應 req->productId。 |
| product 和 list？ | product 是一筆產品物件；list 是當頁多筆產品及分頁資訊。 |
| 找不存在的產品？ | findOrFail 找不到時，由 Laravel 回應404。 |
| View 要再查產品嗎？ | 不用，透過 product 讀欄位與關聯即可。 |
| specs 沒寫在 with 裡？ | 老師讀 product->specs 時仍可延遲查詢，不把未預載誤判為關聯不可使用。 |

## 6. 先前圈選的三處

### 無資料訊息為何沒顯示

定位：`front/product/list.blade.php` → isEmpty 判斷與 empty-state 區塊。

老師原寫 `class="empty-state hidden"`。修正建議移除 hidden；若另有 JS 控制，需核對，不能只看名字。

| 程式 | 誰處理 |
| --- | --- |
| list->isEmpty() | 後端決定要不要產生無資料 HTML |
| hidden 對應的 CSS | 瀏覽器可能把已存在的 HTML 藏起來 |

沒看到文字不代表沒有產生 HTML。hidden 是 class 名，實際隱藏效果取決於 CSS。empty(list) 也不能與分頁物件的 isEmpty 當成完全等價。

### data->types->title 為何可能失敗

定位：同一列表 → product-info 的 product-cat。

| 部分 | 取得什麼 |
| --- | --- |
| data | 目前產品物件 |
| data->types | 所屬類別物件，找不到時是 null |
| data->types->title | 讀類別的 title，例如「杯具」 |

【額外補強，非老師原碼】先判斷 data->types，再顯示 title；找不到可顯示「未分類」。這只避免畫面讀 null，不修復資料庫關聯。未分類不代表產品被刪；可能分類已刪、type_id 空白或錯誤。

### {!! !!} 與 {{ }}

定位：`front/product/detail.blade.php` → 商品說明區塊。

| 寫法 | 內容是 `<strong>特價</strong><br/>商品` 時 |
| --- | --- |
| `{{ $product->content }}` | 跳脫 HTML，畫面看到標籤文字 |
| `{!! $product->content !!}` | 原樣輸出，瀏覽器解析 HTML，顯示粗體與換行 |

老師商品內容允許 HTML，且後台會轉換換行，因此使用原樣輸出。額外提醒：不可信內容需先清理，儲存進資料庫不等於安全；本次未新增清理功能。

## 7. 縮圖迴圈、active 與切換大圖

定位：`front/product/detail.blade.php` → 圖片縮圖迴圈與 switchImg()。

```blade
@foreach ($product->photos as $i => $data)
    <div class="gallery-thumb ph {{ $i == 0 ? 'active' : '' }}"
         data-big="{{ $data->big() }}"
         onclick="switchImg(this)">
        <img src="{{ $data->small() }}">
    </div>
@endforeach
```

| 問答 | 釐清 |
| --- | --- |
| foreach 的 =>？ | 分開鍵與值：左邊 i 接索引，右邊 data 接圖片物件，不是把 i 指派給 data。 |
| i 是圖片資料庫 id？ | 不是。這次查出的集合索引為0、1、2；圖片 id 可能是12、18、25。 |
| 為什麼多寫 i？ | 要辨認第一張圖，給初始 active。只要資料時可寫 as data。 |
| i==0 ? 'active' : ''？ | 第一張加 active，其他回傳空字串；三元運算是條件、成立值、不成立值。 |
| 直接每輪都寫 active？ | 每張縮圖初始都會高亮，但大圖仍只顯示一張。 |
| 完全不加初始 active？ | 第一張大圖仍顯示，但剛開頁面所有縮圖無高亮；點擊後 JS 仍會替該縮圖加 active。 |
| this 是誰？ | 綁 onclick 的縮圖 div，不是固定指裡面的 img。 |
| data-big／dataset.big？ | HTML 自訂屬性記大圖網址，JS 用 thumb.dataset.big 讀取。 |

```javascript
// 老師原寫法
function switchImg(thumb) {
    document.querySelectorAll('.gallery-thumb')
        .forEach(t => t.classList.remove('active'));
    thumb.classList.add('active');
    document.getElementById('main-img').src = thumb.dataset.big;
}
```

先取消所有縮圖選取，再標示被點的縮圖，最後換大圖 src。只改目前頁面的 src 與 class，不更新資料庫，網址不改變。Blade 負責初始狀態，JS 負責點擊後更新。

## 8. 修正與驗收紀錄

| 標示 | 位置／內容 |
| --- | --- |
| 修正 | Controller 讀取 typeId，product_name 拼字 |
| 調整 | 列表原用 Route::any；實作依 GET 表單與連結改 get，不把 GET 搜尋誤認成必須 POST |
| 修正 | Navbar `/product` 改 Laravel 的 `/products` |
| 修正 | 詳情分類 product->typeId 改 type_id；spec 改 specs；prodcut-cat-tag 改 product-cat-tag |
| 修正 | 商品說明 if 補 endif；無資料區塊移除 hidden |
| 額外補強 | 無分類顯示未分類，不當作老師原碼 |
| 待核對，非本次新增教學 | 共用 layout 的輪播初始化應確認 heroSlides 存在；先前指出風險，未獨立驗收該修正 |

- 已驗收：列表名稱／價格／中圖、分類、關鍵字與無資料提示。
- 已驗收：詳情產品資料、規格、說明、縮圖點擊切換大圖。
- 對話理解：不存在產品會404；未另外聲稱實際測了任意不存在的網址。
- 未納入：購物車、額外 HTML 清理功能。
- 分頁條件保留已解釋；不虛構有超過12筆資料的跨頁實測。
