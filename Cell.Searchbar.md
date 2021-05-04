# Class: Searchbar
## [Cell](Cell).Searchbar(options)

#### new Searchbar(options)

Cell.Searchbar.

##### Parameters:

| Name    | Type   | Description |
| ------- | ------ | ----------- |
| options | Object | 選項 dom <br/> [Properties](#properties) |

###### Properties

| Name             | Type             | Attributes   | Default     | Description |
| ---------------- | ---------------- | ------------ | ----------- | ----------- |
| replaceTo        | Selector         | \<optional\> |             | 建立在已存在的節點 |
| appendTo         | Selector         | \<optional\> |             | 放在已存在的節點之下 icon |
| faicon           | String           | \<optional\> | 'fa-search' | font awesome icon (false時取消顯示icon) display input |
| placeholder      | String           | \<optional\> |             | placeholder in HTML |
| displayValue     | String           | \<optional\> |             | default value of display input |
| displayName      | String           | \<optional\> |             | name of display input |
| oninput          | [Cell.Searchbar.oninput](#oninput-data) | \<optional\> |  | 輸入時的 handler |
| onchange         | [Cell.Searchbar.onchange](#onchange-displayvalue-value)   | \<optional\> |  | 輸入時的 handler |
| onchange         | [Cell.Searchbar.onfocus](#onfocus-event-displayvalue-value)     | \<optional\> |  | focus的 handler |
| autofocus        | Boolean          | \<optional\> | false       | 是否自動foucs |
| focusClean       | Boolean          | \<optional\> | false       | focus後是否清除值 (不會觸發change) |
| required         | Boolean          | \<optional\> |             | 是否必填 form input |
| name             | String           | \<optional\> |             | name of input |
| value            | String           | \<optional\> |             | default value of input search |
| searchUrl        | String           | \<optional\> |             | 建議來源 從此URL取得搜尋建議 |
| varName          | String           | \<optional\> | 'q'         | 變數名稱 使用者在input上輸入的值，會以這個變數名稱傳送到後端 |
| pattern          | Array.\<String\> | \<optional\> |             | 特徵 用於分割關鍵字 |
| searchData       | Object           | \<optional\> |             | 搜尋建議時送到後端的資料 |
| emptyMessage     | String           | \<optional\> |             | 當輸入框為空、搜尋結果為零時的提示訊息 |
| notFindMessage   | String           | \<optional\> |             | 當搜尋結果為零時的提示訊息 |
| autoFristPropose | Boolean          | \<optional\> |             | 自動選取搜尋結果的第一個結果 propose |
| autoSearch       | Boolean          | \<optional\> | false       | 當 focus input 時是否立即顯示建議 |
| labelName        | String           | \<optional\> |             | 做為 Label 的欄位名稱 |
| valueName        | String           | \<optional\> |             | 做為 Value 的欄位名稱 |
| formatter        | [Cell.Searchbar.formatter](#formatter-item-propose) | \<optional\> |  | 格式化搜尋建議 complete |
| oncomplete       | [Cell.Searchbar.oncomplete](#oncomplete-value-displayvalue-data) | \<optional\> |  | 送出時的 handler |
| changeUrl        | Boolean          | \<optional\> | false       | 是否改變網址 |
| data             | Object           | \<optional\> |             | 完成時送到後端的資料 |
| matchPropose     | Boolean          | \<optional\> | true        | 一定要符合至少一個搜尋結果，否則不執行 (只有在有提供建議時有效) |
| completeClean    | Boolean          | \<optional\> | false       | 完成後清空 |

> Author:        Lruihao


## Methods

#### addPropose(propose) → {[Cell.Searchbar](Cell.Searchbar)}

增加搜尋建議

##### Parameters:

| Name | Type | Description |
| ---- | ---- | ----------- |
| propose | [Cell.Searchbar.Propose](#propose) | 建議 |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### blur() → {[Cell.Searchbar](Cell.Searchbar)}

blur

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### complete() → {[Cell.Searchbar](Cell.Searchbar)}

完成

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### focus() → {[Cell.Searchbar](Cell.Searchbar)}

focus

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### getDisplayValue() → {String}

取得顯示值

##### Returns:

Type:

- String

#### getValue() → {String}

取得輸入值

##### Returns:

Type:

- String

#### reset(doComplete) → {[Cell.Searchbar](Cell.Searchbar)}

重置

##### Parameters:

| Name       | Type    | Description     |
| ---------- | ------- | --------------- |
| doComplete | Boolean | 是否執行完成事件 |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### resetPropose() → {[Cell.Searchbar](Cell.Searchbar)}

重置搜尋建議

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### resetPropose() → {[Cell.Searchbar](Cell.Searchbar)}

重新排配建議位置

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### search(selectFirst<sub>*opt*</sub>) → {[Cell.Searchbar](Cell.Searchbar)}

搜尋建議

##### Parameters:

| Name        | Type | Attributes   | Default | Description      |
| ----------- | ---- | ------------ | ------- | ---------------- |
| selectFirst | Bool | \<optional\> | true    | 自動選擇第一個建議 |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### selectPropose(propose, triggerEnter<sub>*opt*</sub>) → {[Cell.Searchbar](Cell.Searchbar)}

選擇建議
如果上層沒有 form，就 blur
如果上層有 form，且有下一個 input 就 foucs 到下一個 input，否則 blur

##### Parameters:

| Name         | Type    | Attributes   | Default | Description  |
| ------------ | ------- | ------------ | ------- | ------------ |
| propose      | Element |              |         |              |
| triggerEnter | Bool    | \<optional\> | true    | 是否觸發Enter |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### setRequired(required) → {[Cell.Searchbar](Cell.Searchbar)}

設定是否必填

##### Parameters:

| Name     | Type | Description |
| -------- | ---- | ----------- |
| required | Bool |             |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### setSearchData(data) → {[Cell.Searchbar](Cell.Searchbar)}

設定搜尋資料

##### Parameters:
| Name | Type   | Description |
| ---- | ------ | ----------- |
| data | Object |             |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### setSearchUrl(url) → {[Cell.Searchbar](Cell.Searchbar)}

設定搜尋URL

##### Parameters:

| Name | Type   | Description |
| ---- | ------ | ----------- |
| url  | string |             |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)

#### setValue(propose) → {[Cell.Searchbar](Cell.Searchbar)}

修改值

##### Parameters:

| Name    | Type   | Description |
| ------- | ------ | ----------- |
| propose | Object | 需符合建議   |

##### Returns:

Type:

- [Cell.Searchbar](Cell.Searchbar)


## Type Definitions

#### formatter(item, propose)

##### Parameters:

| Name    | Type    | Description  |
| ------- | ------- | ------------ |
| item    | Element | 建議的節點    |
| propose | Object  | 建議          |


#### onblur(displayValue, value)

##### Parameters:

| Name         | Type   | Description |
| ------------ | ------ | ----------- |
| displayValue | String | 目前標籤     |
| value        | String | 目前值       |


#### onchange(displayValue, value)

##### Parameters:

| Name         | Type   | Description |
| ------------ | ------ | ----------- |
| displayValue | String | 目前標籤     |
| value        | String | 目前值      |


#### oncomplete(value, displayValue, data)

##### Parameters:

| Name         | Type   | Description   |
| ------------ | ------ | ------------- |
| value        | String | 目前值        |
| displayValue | String | 目前標籤      |
| data         | Object | 目前的查詢資料 |


#### onfocus(event, displayValue, value)

##### Parameters:

| Name         | Type   | Description |
| ------------ | ------ | ----------- |
| event        | Object | event       |
| displayValue | String | 目前標籤     |
| value        | String | 目前值       |


#### oninput(data)

##### Parameters:

| Name | Type   | Description   |
| ---- | ------ | ------------- |
| data | Object | 目前的查詢資料 |

#### Propose

也可以自己定義更多的內容

##### Type:

- Object