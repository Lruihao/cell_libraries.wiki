# Class: Grid
## Cell.Grid(options)

#### new Grid(options)

Cell.Grid

##### Parameters:
| Name    | Type   | Description      |
| :-----: | :----: | :--------------: |
| options | Object | 選項（[Properties](#properties)）|

###### Properties:
| Name           | Type             | Attributes   | Default                         | Description                           |
| :------------: | :--------------: | :----------: | :-----------------------------: | :-----------------------------------: |
| appendTo       | Selector         | \<optional\> | &#39;.Cell-main-container&#39; | 父節點                                 |
| replaceTo      | Selector         | \<optional\> |                                 | 取代現有節點                           |
| id             | String           | \<optional\> |                                 | Grid Dom ID                           |
| emptyMessage   | String           | \<optional\> | &#39;No any more&#39;           | 資料為空時的提示訊息                    |
| loadingMessage | String           | \<optional\> | &#39;Loading&#39;               | 載入資料時的提示訊息                    |
| pageDataCount  | Int              | \<optional\> |  15                             | 每頁資料數量 (不建議更改，數字越大會造成系統效能越差) false 為不採用分頁讀取 |
| url            | String           |\<optional\>  |                                 | URL，從後台取得資料的 URL               |
| data           | Array.\<Object\> | \<optional\> |                                 | 既有資料 (需跟[Cell.Grid.Field](Cell.Grid#field)配合) |
| fields         | Array.\<[Cell.Grid.Field](Cell.Grid#field)\>                       | \<optional\>  | | 欄位設定              |
| identify       | String           | \<optional\> |                                 | 資料識別子 (當設定時，資料不能重複識別子) |
| query          | Object           | \<optional\> |                                 | 預設的查詢條件                          |
| onaddItem      | [Cell.Grid.onaddItem](Cell.Grid#onadditem-item)                    | \<optional\>  | | 新增資料列時的 handler |
| onclick        | [Cell.Grid.onclick](Cell.Grid#onclick-item)                        | \<optional\>  | | 單擊資料列時的 handler |
| ondblclick     | [Cell.Grid.ondblclick](Cell.Grid#ondblclick-item)                  | \<optional\>  | | 雙擊資料列時的 handler |
| onmouseover    | [Cell.Grid.onmouseover](Cell.Grid#onmouseover-e-item)              | \<optional\>  | | 移過資料列時的 handler |
| onselected     | [Cell.Grid.onselected](Cell.Grid#onselected-e-items-multiselected) | \<optional\>  | | 選中資料列時的 handler |
| onerror        | [Cell.Grid.onerror](Cell.Grid#onerror-e)         | \<optional\>  | | 當拉資料發生錯誤時 handler |
| onload         | [Cell.Grid.onload](Cell.Grid#onload)           | \<optional\>  | | 當成功讀取完成資料時 handler |
| onreset        |  function        | \<optional\> |                                 | 重置Grid時的 handler                      |


### Methods

#### addItem(data, top<sub>***opt***</sub>) → {[Cell.Grid](Cell.Grid)}
增加單筆Item

##### Parameters:
| Name | Type    | Attributes   | Default | Description |
| :--: | :-----: | :----------: | :-----: | :---------- |
| data | Object  |              |         | 資料        |
| top  | Boolean | \<optional\> | false   | 新增在前面   |

##### Returns:

Type  
- [Cell.Grid](Cell.Grid)


#### addItems(dataset, top<sub>***opt***</sub>) → {[Cell.Grid](Cell.Grid)}
增加多筆item

##### Parameters:
| Name | Type    | Attributes   | Default | Description |
| :--: | :-----: | :----------: | :-----: | :---------- |
| dataset | Object  |           |         | 資料集       |
| top  | Boolean | \<optional\> | false   | 新增在前面   |

##### Returns:

Type  
- [Cell.Grid](Cell.Grid)


#### checkDataCount() → {Cell.Grid.Item}
檢查有沒有資料

##### Returns:

Type  
- Cell.Grid.Item


##### Returns:
HTML 碼，可放到 Grid formatter 中

Type  
- jQuery


#### getFirstItem() → {Cell.Grid.Item}
取得第一筆資料

##### Returns:

Type  
- Cell.Grid.Item


#### getItem(dataId) → {Element}
根據DataId取得item

##### Parameters:
| Name   | Type   | Description |
| :---: | :----: | :---------: |
| dataId | String | 資料id      |

##### Returns:

Type  
- Element


#### getItemCount() → {number}
取得資料總筆數

##### Returns:

Type  
- Number


#### getItemData(item, key<sub>*opt*</sub>) → {String|Object}
取得 Item 資料

##### Parameters:
| Name | Type    | Attributes   | Default | Description |
| :--: | :-----: | :----------: | :-----: | :---------- |
| item | Element |              |         | 資料列       |
| key  | String	 | \<optional\> | null    | 指定欄位     |

##### Returns:
datas
Type  
- String | Object


#### getItemId(items) → {Mixed}
取得 Item ID

##### Parameters:
| Name  | Type    | Description |
| :---: | :-----: | :---------: |
| items | Element | 資料列      |

##### Returns:

Type  
- Mixed

#### getItems(enabled = false) → {Array.\<Element\>}
获取所有资料列

##### Parameters:
| Name  | Type      | Attributes   | Default | Description |
| :---: | :-----:   | :----------: | :-----: | :----------: |
| enabled | Boolean | Attributes   | Default | 是否只獲取可選中的 item |

##### Returns:
Type  
- Array.\<Element\>

#### getItemsData(key, items) → {Array}
取得所有Item的資料

##### Parameters:
| Name  | Type    | Description |
| :---: | :-----: | :---------: |
| key   | String  | 指定欄位     |
| items | Element | 資料列       |

##### Returns:
datas  
Type  
- Array


#### getSelection() → {Array.\<Element\>}
取得選擇列

##### Returns:

Type  
- Array.\<Element\>


#### getSelectionVal(key) → {Array|String}
取得選擇列的值

##### Parameters:
| Name | Type   | Description |
| :--: | :----: | :---------: |
| key  | String | 欄位名稱    |

##### Returns:

Type  
- Array | String


#### load()
利用URL 取得資料

reload() → {[Cell.Grid](Cell.Grid)}

重新載入

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### removeItems(ids) → {[Cell.Grid](Cell.Grid)}

透過ID 移除item

##### Parameters:

| Name | Type  | Description |
| :--: | :---: | :---------: |
| ids  | Array |             |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### removeSelection(items) → {[Cell.Grid](Cell.Grid)}

移除選中的 Items

##### Parameters:

| Name  | Type  | Description  |
| :---: | :---: | :----------: |
| items | Array | 要移除的 Item |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### reset()

重置

#### selectItem(item) → {[Cell.Dialog](Cell.Dialog)}

選擇單筆資料列

##### Parameters:

| Name | Type    | Description |
| :--: | :-----: | :---------: |
| item | Element | 資料列       |

##### Returns:

Type

- [Cell.Dialog](Cell.Dialog)

#### setItem(dataIds, data) → {[Cell.Grid](Cell.Grid)}

設定欄位值

##### Parameters:

| Name    | Type         | Description |
| :-----: | :----------: | :---------: |
| dataIds | Array/String | 資料 ID     |
| data    | Object       | 資料        |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### setItemColVal(dataIds, field, value) → {[Cell.Grid](Cell.Grid)}

設定欄位值

##### Parameters:
| Name    | Type         | Description |
| :-----: | :----------: | :---------: |
| dataIds | Array/String | 資料 ID     |
| field   | String       | 欄位名稱     |
| value   | String       | 設定值       |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### setItemEnabled(item) → {[Cell.Grid](Cell.Grid)}

啟用資料列

##### Parameters:
| Name    | Type         | Description |
| :-----: | :----------: | :---------: |
| item    | Element      | 要啟用資料列的資料列 |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### setItemsDisabled(items) → {[Cell.Grid](Cell.Grid)}

禁用資料列，禁用後不可選中

##### Parameters:
| Name    | Type         | Description |
| :-----: | :----------: | :---------: |
| items   | Array\<Element\> | 要禁用的資料列 |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### setQuery(query) → {[Cell.Grid](Cell.Grid)}

設定查詢

##### Parameters:
| Name  | Type   | Description |
| :---: | :----: | :---------: |
| query | Object | 查詢條件     |

##### Returns:
Type
- [Cell.Grid](Cell.Grid)

#### setSelection(items) → {[Cell.Dialog](Cell.Grid)}

設定選擇列

##### Parameters:

| Name  | Type              | Description |
| :---: | :---------------: | :---------: |
| items | Array.\<Element\> | 資料列       |

##### Returns:

Type
- [Cell.Dialog](Cell.Dialog)

#### setSort(fieldName) → {[Cell.Grid](Cell.Grid)}

設定排序

##### Parameters:
| Name      | Type   | Description |
| :-------: | :----: | :---------: |
| fieldName | String | 欄位名       |

##### Returns:

Type

- [Cell.Grid](Cell.Grid)

#### setUrl(url) → {[Cell.Grid](Cell.Grid)}

設定URL，設定後會自動刷新

##### Parameters:

| Name | Type   | Description |
| :--: | :----: | :---------: |
| url  | string | URL         |

##### Returns:

Type
- [Cell.Grid](Cell.Grid)

### Type Definitions

#### Field

##### Type:

- Object

##### Properties:

|   Name    |                             Type                             |                    Description                     |
| :-------: | :----------------------------------------------------------: | :------------------------------------------------: |
|   name    |                            String                            |                       欄位名                       |
|   label   |                            String                            |                      欄位標籤                      |
|  hidden   |                           Boolean                            | 是否隱藏欄位 (原 width: &#39;hidden&#39; 已經棄用) |
| sortable  |                           Boolean                            |                    是否可以排序                    |
| formatter | [Cell.Grid.FieldFormatter](Cell.Grid#fieldformatter-item-td-value) |                   格式化 handler                   |

#### FieldFormatter(item, td, value)

##### Parameters:

| Name  | Type    | Description  |
| :---: | :-----: | :----------: |
| item  | Element | 目前所在 item |
| td    | Element | 目前所在col   |
| value | Element | 目前值        |

#### onaddItem(item)
Tips: onaddItem 時可通過給 item 添加 Class '.disabled' 達到禁用資料列選中的功能

##### Parameters:

| Name | Type    | Description    |
| ---: | :-----: | :------------: |
| item | Element | 目前新增的 item |

#### onclick(item)

##### Parameters:

| Name | Type    | Description |
| :--: | :-----: | :---------: |
| item | Element | 點擊的 item  |

#### ondblclick(item)

##### Parameters:

| Name | Type    | Description |
| :--: | :-----: | :---------: |
| item | Element | 點擊的 item |

#### onerror(e)

##### Parameters:

| Name | Type   | Description |
| :--: | :----: | :---------: |
| e    | Object | event       |

#### onload()

> Since:1.0.0.190420

#### onmouseover(e, item)

##### Parameters:

| Name | Type    | Description |
| :--: | :-----: | :---------: |
| e    | Object  | event       |
| item | Element | 移過的 item |

#### onselected(e, items, multiSelected)

##### Parameters:

| Name          | Type                      | Description        |
| :-----------: | :-----------------------: | :----------------: |
| e             | Object                    | event              |
| items         | Array.\<Cell.Grid.Item\> | 目前選中的所有 Item |
| multiSelected | Boolean                   | 是否多選            |