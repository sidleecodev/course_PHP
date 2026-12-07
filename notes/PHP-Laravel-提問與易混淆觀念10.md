# PHP／Laravel 提問與易混淆觀念 10：API 與 Vue

> 更新：2026-12-07。依老師「10.api.txt」與本次問答整理；保留老師原設定、修正及額外示例的界線。
> 前台產品問答見 [[PHP-Laravel-提問與易混淆觀念09]]；中圖見 [[PHP-Laravel-提問與易混淆觀念06]]。

## 1. 兩個專案，各自有路由

| 專案 | 目前用途 | 家用位置 |
| --- | --- | --- |
| Laravel project1151013 | Blade 前台與產品 JSON API | `D:/php-learning/project1151013` |
| Vue project1151118 | 共用 Layout 與產品頁元件雛形 | `D:/php-learning/vue/project1151118` |

| 問答 | 釐清 |
| --- | --- |
| Vue /product 與 Laravel /api/product 相同？ | 不同。前者由瀏覽器 Vue Router 選元件；後者由 Laravel 路由執行 Controller 提供 JSON。 |
| Vue 頁面能開，資料失敗是 router/index.js 錯？ | 不一定，還要核對 API 請求網址、Controller 回傳與前端處理。 |
| API 有回傳類別，Vue 自動顯示？ | 不會，Vue 仍需寫請求與顯示程式。老師 Product.vue 目前只是「產品頁」。 |

## 2. 為什麼自動加 /api，卻不加 /web

定位：`bootstrap/app.php` → withRouting()。

```php
// 老師新增 api 參數，其餘既有設定保留
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
)
```

| 疑問 | 釐清 |
| --- | --- |
| 為什麼 api.php 路由自動加 /api？ | withRouting 的 api 載入機制預設套用 /api 前綴，不是檔名自帶魔法。 |
| 為什麼 web 不加 /web？ | web、api 是兩種載入設定，預設規則不同；不是把冒號前名稱一律接到網址。 |
| api: 可以隨便換字？ | 不行，這是方法已定義的 PHP 具名參數，改成未定義名稱會報未知具名參數。不是自訂變數。 |
| api.php 檔名可改？ | 可以，但 bootstrap 設定的路徑必須同步；/api 前綴也可用設定調整。現在沿用老師設定。 |
| 在 api.php 再寫 api/product？ | 預設會組成 /api/api/product，不需重複前綴。 |

### 載入錯誤的實際排查

加入 api: 後，執行 make:controller 時停在 RouteFileRegistrar::register，提供的片段指向 routes/api.php。當時判斷最可能檔案尚未建立，並未完整取得最上方訊息，不能僅憑堆疊斷言唯一原因。

處理順序修正：先用 VSCode 手動建立 `routes/api.php`，只放 `<?php`；再啟用設定或執行 Controller 建立指令，完成後補路由。Artisan 啟動也會載入路由，缺檔可能連建立指令都被阻擋。後續使用者確認 API 成功。

## 3. 類別 API 與 Unicode

定位：`routes/api.php`、`app/Http/Controllers/Api/ApiProductController.php` 的 types()。

```php
// 老師原寫法
Route::get("product/types", [ApiProductController::class, "types"]);

public function types()
{
    return response()->json(ProductType::get());
}
```

預設開發網址：`http://127.0.0.1:8000/api/product/types`。

| 問答 | 釐清 |
| --- | --- |
| 沒 return view，為何仍看到內容？ | 瀏覽器也能顯示 HTTP 回傳的 JSON；它是資料，不是 Blade 網頁版型。 |
| 回傳 `\u985e\u5225\u4e00` 正常嗎？ | 正常，是「類別一」的 JSON Unicode 跳脫表示；前端解析後得到正常中文，不用改資料庫。 |
| 誰收到 response？ | 發出該次請求的瀏覽器或程式，不是自動廣播給所有 Vue 頁面。 |

已實測回傳類別一／類別二，與資料庫相符。

## 4. 產品列表 API 與分頁 JSON

定位：ApiProductController::list()；原老師筆記只有查詢、尚未 return。

| 標示 | 本次處理 |
| --- | --- |
| 修正錯誤 | req->type_id 改 req->typeId，porduct_name 改 product_name |
| 補完未完成部分 | paginate 後加入 return response()->json($list)，不是老師原筆記已有的結尾 |
| 老師路由 | `Route::get("product", [ApiProductController::class, "list"]);` |

```php
$list = $sql->paginate(12);
// 本次補完
return response()->json($list);
```

| JSON 欄位 | 用途 |
| --- | --- |
| data | 當頁產品資料，最多12筆 |
| current_page | 目前頁碼 |
| per_page | 每頁上限，本例12 |
| total | 符合查詢條件的總筆數 |

你回答第一頁最多12筆正確；list 是完整分頁結果，不只有12筆產品本身。例如總共25筆，不會一次全放第一頁 data。

已驗收 `/api/product`、`?typeId=1`、`?keyword=實際關鍵字` 的 JSON 與篩選。API detail 有路由但老師未提供方法，留待續課，沒有自行新增。

## 5. Vue 啟動入口、App 與 Layout

定位：筆記 Vue 區段的 `src/App.vue`、`src/router/index.js`、`src/views/Layout.vue`、`src/views/Product.vue`。main.js 的討論是啟動原理補充；原筆記沒貼 main.js，使用者後來引用含 store 的啟動程式。

```javascript
// 使用者引用的啟動寫法
createApp(App).use(store).use(router).mount("#app");
```

| 程式 | 作用 |
| --- | --- |
| import App from "./App.vue" | 取得元件；App 是引入時使用的名稱 |
| createApp(App) | 指定 App 為根元件，不是因為寫在第一個就自動成根元件 |
| use(store) | 安裝狀態管理功能；不表示一層畫面 |
| use(router) | 安裝路由功能；排列不是元件父子層級 |
| mount("#app") | 把應用程式顯示在 HTML 的 id=app 容器 |

| 問答 | 釐清 |
| --- | --- |
| 根元件固定叫 App.vue？ | 不一定，是慣例；createApp 收到哪個元件，哪個就是根元件。改名需同步引用。 |
| App 目前只有 router-view，為何另留檔案？ | 提供固定最外層，路由可換 Layout 或其他頁面，不必每條路由都用同一版型。 |
| 改 import App from "./Layout.vue" 可以？ | 路徑先要正確：老師 Layout 在 views，從 main.js 應為 ./views/Layout.vue。能用 Layout 當根元件，但若第一層路由仍 component:Layout，會重複套兩層版型，不能只改 import。 |
| 因為 import App 才知道顯示 Layout？ | 不是。import 取得元件、createApp 選根元件；路由 component 才決定 RouterView 顯示誰。 |

## 6. router-view 為什麼知道顯示父層／子層

老師的 App.vue：

```vue
<template>
  <router-view />
</template>
```

老師路由節錄：

```javascript
{
  path: "/",
  name: "home",
  component: Layout,
  children: [
    { path: "", redirect: "/product" },
    {
      path: "product",
      name: "productList",
      component: () => import("@/views/Product.vue"),
      meta: { title: "產品介紹" },
    },
  ],
}
```

### 你要從哪裡看對應關係

先看 router/index.js 的 children 層級，再從根元件往內追 RouterView，而不是依檔名猜。

| 開啟 /product 時 | 路由指定 | 畫面對應 |
| --- | --- | --- |
| 第一層路由 | component:Layout | App 裡最外層 router-view 顯示 Layout |
| 第二層 children | component:Product | Layout 裡下一層 router-view 顯示 Product |

Vue Router 會追蹤 RouterView 的巢狀深度；第一個對應第一層，裡面的下一個對應下一層。不是由 App 檔名、template 標籤或示例文字的先後順序決定層級。

| 反覆卡住的地方 | 精確說法 |
| --- | --- |
| 「顯示位置」是哪裡？ | 元件模板中寫 router-view 的那個位置，不是固定畫面中央，也不是 CSS 座標。 |
| template 決定讀第幾層？ | template 定義元件畫面；RouterView 在路由元件樹中的深度，才決定匹配層級。 |
| 「上面的文字／下面的文字」有功能？ | 只是助手示例，用來看插入順序，不是特殊語法。 |
| 不放 router-view？ | 不會自動替你插入路由元件；App 只有「你好」就只顯示那段內容。 |
| Layout 裡永遠指 Product？ | 不是，看目前匹配的子路由；有其他 children 時可顯示其他元件。 |
| index.js 沒寫 App 對應 Layout？ | App 是 main.js 啟動指定；App 的第一層 RouterView 依路由第一層 component 顯示 Layout，無需另寫 App 名稱。 |

### 原筆記與額外 about 示例不可混淆

老師原碼的 /about 在 children 外面，是第一層，直接在 App 的 RouterView 顯示 AboutView，不共用 Layout。助手曾示範把 about 放 children 裡，該示例才會保留 Layout，只換中間內容。它不是老師目前設定，不要求加入專案。

## 7. path、redirect、name、meta

定位：`src/router/index.js` → routes。

| 設定／問題 | 正確理解 |
| --- | --- |
| path | 匹配網址；children 的 "product" 接父層 /，形成 /product。 |
| path 前有 /？ | 是絕對路徑；不能只因寫 /product 就當成會自動處理首頁 /。 |
| path:"" | 父路徑後沒有其他路徑，本例就是 /。 |
| redirect:"/product" | 開 / 時轉到 /product，網址會改變；產品頁內容由 component 指定。 |
| 為何不能只留 product？ | 可以只留產品路由，但開 / 時會載入 Layout，中間沒有預設子頁面；redirect 是安排首頁入口。 |
| name:"home"？ | 自訂路由名稱，不代表網址 /home，不會自動載入 Home.vue。 |
| name 一定要取？ | 不一定。取名可透過名稱建立連結；路徑修改但名稱保留時，不用逐處改使用名稱的連結。名稱應唯一。 |
| meta.title 是 Product.vue 的 title？ | 更精確是這條路由的附加資料，不是元件自動顯示的標題。 |
| meta 顯示在哪裡？ | 預設哪裡都不顯示，需程式讀取後決定用途。 |

【額外用法示例，非老師原碼】：

```vue
<router-link :to="{ name: 'productList' }">產品介紹</router-link>
```

```vue
<template>
  <h1>{{ $route.meta.title }}</h1>
</template>
```

第二段顯示頁面 h1，不會因此改瀏覽器分頁標題；分頁標題需另外設定 document.title。本次只解釋，未新增標題程式。

## 8. Axios 是什麼，為何用它

定位：筆記「要連到後端用」→ `npm install axios`。

| 問答 | 釐清 |
| --- | --- |
| 一定要 Axios 才能連後端？ | 不一定。Axios 是 HTTP 請求工具，與 jQuery $.ajax 的用途相似，也能用瀏覽器內建 fetch；目前老師選 Axios。 |
| 安裝完自動取得 API？ | 不會，要另外寫請求、接收回應、顯示資料。 |
| 它是 Vue Router？ | 不是。Router 切換頁面元件；Axios 發 HTTP 請求取得資料。 |
| API有分類，Vue會自動顯示？ | 不會。API提供 JSON，Vue需要取得並製作畫面。 |

【額外解釋示例，原筆記未實作】：`axios.get("http://127.0.0.1:8000/api/product/types")` 表示向 Laravel 發 GET。未把此示例擴充成完整 Vue 串接或當作已驗收功能。

## 9. 開發、打包與 Apache

定位：筆記 Vue 啟動／打包指令、Apache 設定區塊。

| 指令 | 作用 |
| --- | --- |
| npm install | 在新電腦依專案設定安裝依賴；環境準備補充 |
| npm run serve | 老師 Vue CLI 開發伺服器，可即時重編譯 |
| npm run build | 打包 Vue 原始程式成 HTML／JS／CSS 等，輸出 dist |
| npm install axios | 安裝請求工具，不自動撰寫串接 |

| 問答 | 釐清 |
| --- | --- |
| serve 也可用 dev？ | 只有 package.json 的 scripts 有定義才能用，不是通用別名。 |
| 改 src/Product，部署網站會自動更新？ | 沒重新 build 並更新部署檔案，不會。 |
| build 包含 Laravel？ | 不包含，Laravel API 要另外運行。 |
| 放 C:/xampp/web2 就會跑？ | 不會自然生效，需打包檔案、Apache 對應設定與服務啟動。 |
| Apache 執行 .vue？ | 不是。Apache 送打包檔案給瀏覽器，Vue 的 JS 在瀏覽器執行。 |

### localhost:81 如何對應 web2（只說明，未實作驗收）

複製 dist 的全部內容，確保 `C:/xampp/web2/index.html` 存在，不要多套一層 dist。

| 檔案／設定 | 用途與來源 |
| --- | --- |
| httpd.conf 的 Listen 81 | 老師設定，讓 Apache 監聽81；已有不重複，保留原80設定 |
| Include conf/extra/httpd-vhosts.conf | 額外核對，確保載入虛擬主機設定 |
| VirtualHost *:81 | 指定81埠網站 |
| DocumentRoot "C:/xampp/web2" | 指定網站根目錄 |
| Directory 區塊 | 修正原筆記：Require、AllowOverride 放在這裡 |
| DirectoryIndex index.html | 預設入口；補充明確寫出 |
| FallbackResource /index.html | 額外補充：history 模式子路徑交回 Vue 入口，避免直接開 /product 或重新整理找不到實體檔案 |

對話提供的完整設定示例（含額外補充）為：

```apache
<VirtualHost *:81>
    ServerName localhost
    DocumentRoot "C:/xampp/web2"

    <Directory "C:/xampp/web2">
        Require all granted
        AllowOverride All
        DirectoryIndex index.html
        FallbackResource /index.html
    </Directory>
</VirtualHost>
```

不用為此重複新增全域 ServerName。web2 是自訂資料夾名稱，不是 Vue 固定要求。設定後應先 `C:\xampp\apache\bin\httpd.exe -t` 看 Syntax OK，再重啟 Apache。此區域是問答說明與修正建議，不能記為已部署成功。

## 10. Vue 實作錯誤與已驗收結果

### public/index.html 入口

實際執行輸出確認專案用 vue-cli-service serve。Vue CLI 自動注入編譯程式；老師筆記混入的 `<script type="module" src="/src/main.js"></script>` 應移除，不需要混用另一種入口寫法。Vue 的 public/css/style.css 也需存在，不能只放在 Laravel 專案。

### 格式錯誤

附件「貼上的文字 (1)(10).txt」顯示102個 prettier/prettier 錯誤，涉及 router/index.js、Layout.vue、Product.vue。

| 訊息 | 意思 |
| --- | --- |
| Delete ␍ | CRLF 的 CR 與專案換行規則不合，不是要刪文字 |
| Insert ⏎ | 需要換行或檔案末尾換行 |
| Replace ... | 依格式規則調整排版 |

在 Vue 專案另一個終端機執行：

```bash
npm run lint -- --fix
```

沿用老師 lint 修正方向，自動處理換行與排版，不用關閉 ESLint。必要時重啟 serve；修改到命名規則時依老師在既有 rules 加 `"vue/multi-word-component-names": "off"`，不另覆蓋其他設定。使用者後續確認頁面成功。

### 狀態表

| 功能 | 本次狀態 |
| --- | --- |
| Laravel 類別 API | 已驗收 |
| Laravel 產品列表 API、分類與關鍵字 | 本次補完 return 後已驗收 |
| Vue 家用環境與 npm run serve | 已驗收 |
| Vue / 轉 /product，導覽列、頁尾、產品頁文字 | 格式修正後已驗收 |
| API detail() | 老師筆記未提供，留待續課 |
| Vue 用 Axios 取得並顯示產品資料 | 只有原理解釋，未實作 |
| Vue build 與 Apache部署 | 已說明，未實作驗收 |
| 購物車 | 使用者要求排除 |

「本次核心進度完成」不等於全部功能完成，也不等於開發環境成功就是部署成功。
