# Class: Cell

## Cell()

#### new Cell()

Cell 已經實體化於 $c，不建議再自己實體化
> Version: 1.0.0  
> Author: Lruihao  
> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 22](/src/branch/master/public/js/cell.js#L22)

### Classes

* [Confirm](Cell.Confirm)
* [Dialog](Cell.Dialog)
* [Filter](Cell.Filter)
* [Grid](Cell.Grid)
* [Message](Cell.Message)
* [Searchbar](Cell.Searchbar)
* [SingleUploader](Cell.SingleUploader)
* [Tab](Cell.Tab)
* [Tooltip](Cell.Tooltip)
* [Uploader](Cell.Uploader)

### Methods

#### (static) \_getAjaxError(jqXHR, exception) → {string}

取得 Ajax 錯誤訊息

##### Parameters:

| Name      | Type     | Description      |
| :---      | :---:    | :---             |
| jqXHR     | object   | jquery的 XHR 物件 |
| exception | object   | 例外             |

> Source: [cell-ajax.js](/src/branch/master/public/js/cell-ajax.js), [line 19](/src/branch/master/public/js/cell-ajax.js#L19)


##### Returns:

錯誤訊息

- Type: String

#### (static) \_showAjaxError(jqXHR, exception)

顯示 Ajax 錯誤訊息

##### Parameters:

| Name      | Type     | Description       |
| :---      | :---:    | :---              |
| jqXHR     | object   | jquery 的 XHR 物件 |
| exception | object   | 例外              |

> Source: [cell-ajax.js](/src/branch/master/public/js/cell-ajax.js), [line 42](/src/branch/master/public/js/cell-ajax.js#L42)


#### ajax(options) → {[Cell](Cell)}

發送 ajax 請求

##### Parameters:

| Name     | Type     | Description                  |
| ---      | ---      | ---                          |
| options  | Object   | [Properties](#properties) 更多選項設定請參考 jquery ajax |

###### Properties:

| Name     | Type     | Attributes   | Default  | Description     |
| ---      | ---      | ---          | ---      | ---             |
| method   | string   | \<optional\> | \'POST\' | 方法            |
| dataType | string   | \<optional\> | \'json\' | 資料格式         |
| error    | function | \<optional\> | [Cell.\_showAjaxError](Cell#static-_showajaxerror-jqxhr-exception) | 發生錯誤時的 handler |

> Source: [cell-ajax.js](/src/branch/master/public/js/cell-ajax.js), [line 72](/src/branch/master/public/js/cell-ajax.js#L72)

##### Returns:

- Type: [Cell](Cell)

#### ajaxHtml(url, options) → {[Cell](Cell)}

以 Ajax 方式抓取頁面 可在 $c.page.onunload 上建立事件，當換畫面的時候會觸發

##### Parameters:

| Name     | Type     | Description  |
| ---      | ---      | ---          |
| url      | String   | URL          |
| options  | Object   | [Properties](#properties-1) |

###### Properties 
| Name           | Type             | Attributes   | Default           | Description   |
| ---            | ---              | ---          | ---               | ---           |
| appendTo       | String\|Selector | \<optional\> | '.Cell-main-container' | 父節點 |
| pushHistory    | Bool             | \<optional\> | | 是否寫入頁面頁面歷史 |
| replaceHistory | Bool             | \<optional\> | | 是否覆蓋頁面頁面歷史 |
| initPage       | function         | \<optional\> | | 初始化頁面 handler (取得頁面成功後的事件) |

> Source: [cell-ajax.js](/src/branch/master/public/js/cell-ajax.js), [line 173](/src/branch/master/public/js/cell-ajax.js#L173)

##### Returns:

- Type: [Cell](Cell)

#### base64Decode(str) → {string}

將base64 字串解碼

##### Parameters:

| Name | Type | Description |
| ---      | ---      | ---             |
| str      | string   | 字串            |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 512](/src/branch/master/public/js/cell.js#L512)

##### Returns:

- Type: String

#### base64Encode(str) → {string}

將字串轉成 base64

##### Parameters:

| Name | Type | Description |
| ---      | ---      | ---             |
| str      | string   | 字串             |

> Since: 1.0.0.190420  
> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 500](/src/branch/master/public/js/cell.js#L500)


##### Returns:

- Type: String

#### createFieldUser(user, date) → {jQuery}
創建「建立人/編輯人」欄位，需搭配 class `.field-user`

##### Parameters:
| Name    | Type   | Description |
| :--:    | :----: | :---------- |
| user    | Object | 使用者信息   |
| user.name | String | 使用者姓名   |
| user.account | String | 使用者賬號   |
| user.ip      | String | 使用者 IP    |
| date    | String | 創建/修改時間 |

##### Returns:

- Type: jQuery

#### createList(items, node) → {String}

建立 List

##### Parameters:

| Name | Type | Description |
| ---      | ---      | ---             |
| items    | type     |                 |
| node     | type     |                 |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 442](/src/branch/master/public/js/cell.js#L442)

##### Returns:

- Type: String

#### dataTo(key, value) → {[Cell](Cell)}

將資料放到指定的 HTML 當內容，class name 自動將\_轉換為-

##### Parameters:

| Name  | Type   | Description |
| ---   | ---    | ---         |
| key   | String | key         |
| value | String | value       |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 409](/src/branch/master/public/js/cell.js#L409)

##### Returns:

- Type: [Cell](Cell)

#### getCookie(key) → {Object|String}

Get Cookie

##### Parameters:

| Name     | Type     | Description |
| ---      | ---      | ---         |
| key      | String   |             |

##### Returns:

- Type: Object|String

#### getObjects(obj, key, val) → {Object}

取得Obj

##### Parameters:

| Name     | Type     | Description |
| ---      | ---      | ---         |
| obj      | Object   |             |
| key      | String   |             |
| val      | String   |             |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 465](/src/branch/master/public/js/cell.js#L465)

##### Returns:

- Type: Object

#### getTimeSinceMinute(date) → {Number}

將時間字串轉換為時間差距分鐘

##### Parameters:

| Name | Type    | Description |
| ---  | ---     | ---         |
| date | String  | 時間字串     |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 262](/src/branch/master/public/js/cell.js#L262)

##### Returns:
分鐘

- Type: Number

#### minuteDiff(minute, dataType<sub>*opt*</sub>) → {Object|Html}

倒數計時

##### Parameters:

| Name     | Type    | Attributes   | Default    | Description     |
| ---      | ---     | ---          | ---        | ---             |
| minute   | int     |              |            | 分鐘            |
| dataType | String  | \<optional\> | \'object\' | 回傳的格式 object、html |

> Since: 1.0.0  
> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 278](/src/branch/master/public/js/cell.js#L278)

##### Returns:

- Type: Object | Html

#### nl2br(str) → {String}

nl to br

##### Parameters:

| Name | Type   | Description |
| ---  | ---    | ---         |
| str  | String |             |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 488](/src/branch/master/public/js/cell.js#L488)

##### Returns:

經過轉換後的字串

- Type: String

#### formatBytes(bytes, precision) → {String}	
格式化位元組

##### Parameters:

| Name      | Type | Description        |
| ---       | ---  | ---                |
| bytes     | int  | 位元組              |
| precision | int  | 小數點 (default: 2) |

##### Returns:

- Type: String

#### pushHistory(url<sub>*opt*</sub>, initPage<sub>*opt*</sub>) → {[Cell](Cell)}

寫入網頁瀏覽紀錄

##### Parameters:

| Name     | Type   | Attributes | Default  | Description |
| ---      | ---    | ---        | ---      | ---         |
| url      | String | \<optional\> | window.location.pathname | URL |
| initPage | [Cell.initPage](Cell#initpage-querystring) | \<optional\> | | 初始化頁面 handler |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 98](/src/branch/master/public/js/cell.js#L98)

##### Returns:

- Type: [Cell](Cell)

#### querystring(key<sub>*opt*</sub>, url<sub>*opt*</sub>) → {String|Object}

取得 URL Query String 參數

##### Parameters:

| Name | Type   |  Attributes  | Default |  Description  |
| ---  | ---    | ---          | ---     | ---           |
| key  | String | \<optional\> |         | 參數名稱沒有 key 時，返回所有參數 (Object) key = \'./\' 時，可以拿到目前的 URL 檔案名稱 |
| url  | String | \<optional\> | location.search | URL (沒有帶入時，預設為目前頁面網址) |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 339](/src/branch/master/public/js/cell.js#L339)

##### Returns:

Get 參數

- Type: String | Object

#### replaceHistory(url<sub>*opt*</sub>, initPage<sub>*opt*</sub>) → {[Cell](Cell)}

覆蓋網頁瀏覽紀錄

##### Parameters:

| Name     | Type   |  Attributes  |  Default  |  Description  |
| ---      | ---    | ---          | ---       | ---           |
| url      | String | \<optional\> | window.location.pathname | URL |
| initPage | [Cell.initPage](Cell#initpage-querystring) | \<optional\> | | 初始化頁面 handler |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 117](/src/branch/master/public/js/cell.js#L117)

##### Returns:

- Type: [Cell](Cell)

#### requireCSS(filename, lib) → {[Cell](Cell)}

引用平台共用 CSS

##### Parameters:

| Name     | Type   |  Description |
| ---      | ---    | ---          |
| filename | String | 檔案名       |
| lib      | String | 套件名稱      |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 421](/src/branch/master/public/js/cell.js#L421)

##### Returns:

- Type: [Cell](Cell)

#### resetForm(selector, focus<sub>*opt*</sub>, onreset<sub>*opt*</sub>) → {[Cell](Cell)}

重設表單，將表單恢復到預設狀態，並 focus 第一個 input

##### Parameters:

| Name     | Type     | Attributes   | Default | Description |
| ---      | ---      | ---          | ---     | ---         |
| selector | String   |              |         | 表單選擇器   |
| focus    | Boolean  | \<optional\> | true    | 是否自動focus |
| onreset  | function | \<optional\> | | 當重置時 |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 199](/src/branch/master/public/js/cell.js#L199)

##### Returns:

- Type: [Cell](Cell)

#### router(path) → {string}

路由器

##### Parameters:

| Name | Type   | Description |
| ---  | ---    | ---         |
| path | string | controller  |

> Since: 2.0.0  
> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 529](/src/branch/master/public/js/cell.js#L529)

##### Returns:

- Type: String

#### setAutofocus(root) → {[Cell](Cell)}

將根節點中擁有 autofocus 屬性的 Element 進行 focus (主要用於 ajax 取得的頁面無法自動 focus)

##### Parameters:

| Name   | Type   | Description |
| ---    | ---    | ---         |
| root   | String | 根節點      |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 219](/src/branch/master/public/js/cell.js#L219)

##### Returns:

- Type: [Cell](Cell)

#### setIcon(iconLink<sub>*opt*</sub>) → {[Cell](Cell)}
設置網頁icon
##### Parameters:
| Name        | Type     | Attributes   | Default            | Description          |
| :---------- | :------: | :----------- | :----------------- | :------------------- |
| iconLink    |	String	 | \<optional\> | Platform's icon    | custom icon link     |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 583](/src/branch/master/public/js/cell.js#L583)

##### Returns:
- Type: [Cell](Cell)

#### setTitle(removeAutoTitle<sub>*opt*</sub>, title<sub>*opt*</sub>) → {[Cell](Cell)}
動態設置網頁標題  
參數為空則抓取 '.Cell-mod-title[autoTitle!="false"]' 的內容

##### Parameters:	
| Name            |  Type   | Attributes   | Default                                         | Description           |
| :-------------- | :-----: | :----------- | :---------------------------------------------- | :-------------------- |
| removeAutoTitle | Boolean | \<optional\> | false                                           | remove autoTitle 屬性 |
| title           | String  | \<optional\> | $('.Cell-mod-title[autoTitle!="false"]').text() | module title          |

##### Returns:
- Type: [Cell](Cell)

#### setupFlink(selector, option) → {[Cell](Cell)}

將 URL 改成以 Ajax 取得

##### Parameters:

| Name     | Type   | Description |
| ---      | ---    | ---         |
| selector | String | 選擇器       |
| option   | Object | 選項([Properties](#properties-2))    |

###### Properties
| Name     | Type     | Attributes   | Default     | Description  |
| ---      | ---      | ---          | ---         | ---          |
| initData | Object   | \<optional\> | | 初始化資料，初始化目前頁面中的資料 (不刷新頁面，只取得 json 資料，只有同網址時才有效) |
| target   | String   | \<optional\> | a.target | 容器，取得的頁面要放到哪個容器下做為內容 (只有不同網址時才有效)   |
| initPage | function | \<optional\> | | 初始化頁面 (取得頁面成功後的事件，只有不同網址時才有效) |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 61](/src/branch/master/public/js/cell.js#L61)

##### Returns:

- Type: [Cell](Cell)

#### setupForm(selector, submit) → {[Cell](Cell)}

設置表單，增加表單的操作便利性 (自動 focus 第一個input，並在 input 按下 enter 之後自動跳到下個 input，若為表單中最後一個 input 則送出表單，點擊 input 時自動全選內容)

##### Parameters:

| Name     | Type                    | Description       |
| ---      | ---                     | ---               |
| selector | String                  | 表單選擇器         |
| submit   | Cell.setupForm.submit | 資料送出的 handler |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 136](/src/branch/master/public/js/cell.js#L136)
> 
##### Returns:

- Type: [Cell](Cell)

#### setupInput(selector, submit) → {[Cell](Cell)}

設置 Input

##### Parameters:

| Name     | Type                    | Description             |
| ---      | ---                     | ---                     |
| selector | String                  | Input 選擇器             |
| submit   | Cell.setupInput.submit | 按下Enter要執行的callback |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 177](/src/branch/master/public/js/cell.js#L177)

##### Returns:

- Type: [Cell](Cell)

#### setUrlParam(url, paramName, paramValue) → {String}

設定 URL GET 參數

##### Parameters:

| Name       | Type   | Description |
| ---        | ---    | ---         |
| url        | String | |
| paramName  | String | |
| paramValue | String | |


> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 386](/src/branch/master/public/js/cell.js#L386)

##### Returns:

- Type: String

#### stackSticky(type<sub>*opt*</sub>, root<sub>*opt*</sub>, selector<sub>*opt*</sub>) → {[Cell](Cell)}
自動堆疊 sticky (所有 element 產生完畢後再呼叫)  
卷軸節點優先，只要遇到卷軸一律從0開始堆疊  
分頁節點(root, tab)：卷軸節點的繼續堆疊，在同一個分頁節點的堆疊 = 卷軸節點 + 同一分頁節點的堆疊

##### Parameters:
| Name        | Type             | Attributes   | Default                                         | Description                 |
| :---        | :--:             | :---         | :---                                            | :---                        |
| type        |	String	         | \<optional\> | top                                             | css postion sticky 對齊屬性 |
| root        |	String\|Element	 | \<optional\> | document                                        | 開始計算的根節點            |
| selector    |	String\|Element	 | \<optional\> | '.position-sticky:visible, .sticky-top:visible' | 指定堆疊對象                |

> Since 2.0.39  
> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 599](/src/branch/master/public/js/cell.js#L599)

##### Returns:
- Type: [Cell](Cell)

#### timeFormat(date, formater<sub>*opt*</sub>) → {String}
時間格式化

##### Parameters:
| Name        | Type             | Attributes   | Default | Description  |
| :---        | :--:             | :---         | :---    | :---         |
| date        |	String	         |              |         | 時間          |
| formater    |	String       	 | \<optional\> | null    | 時間格式化格式 |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 331](/src/branch/master/public/js/cell.js#L331)

##### Returns:
格式化的時間
- Type: String

#### timeSince(date) → {String}

將時間字串轉換為時間差距字串，如：1小時之前、50秒之前等

##### Parameters:

| Name | Type   | Description |
| ---  | ---    | ---         |
| date | String | 時間字串     |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 231](/src/branch/master/public/js/cell.js#L231)

##### Returns:

時間差距字串

- Type: String

###  Type Definitions 

#### initPage(queryString)

##### Parameters:

| Name        | Type   | Description     |
| ---         | ---    | ---             |
| queryString | Object | URL上的 GET 參數 |

> Source: [cell.js](/src/branch/master/public/js/cell.js), [line 94](/src/branch/master/public/js/cell.js#L94)