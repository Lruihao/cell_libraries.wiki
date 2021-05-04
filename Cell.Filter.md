# Class: Filter
## [Cell](Cell).Filter(options)

#### new Filter(options)

Cell.Filter. updated on 2020/12/11.

#### Parameters:

| Name    | Type   | Description |
| ---     | ---    | ---         |
| options | Object | 選項 ([Properties](#properties)) |

##### Properties: 

| Name      | Type     | Attributes | Description |
| :-------: | :------: | :----------: | :---------------: |
| replaceTo | Selector | \<optional\> |建立在已存在的節點  |
| appendTo  | Selector | \<optional\> |放在已存在的節點之下|
| onchange  | [Cell.Filter.onchange](Cell.Filter#onchange-item-value) | \<optional\>  |值改變時的 handler |
| label     | String   | \<optional\> | 標籤名稱          |
| name      | String   | \<optional\> | 參數名稱          |
| default   | String   | \<optional\> | 預設值            |
| url       | String   | \<optional\> | 選項來源 (回傳的格式與option相同) |
| option    | Object   | \<optional\> | 選項 |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 1882](/src/branch/master/public/js/cell-widget.js#L1882)

### Methods

#### getItemLabel(value) → {String}

取得 Item 的Label

##### Parameters:

| Name  | Type   | Description |
| ---   | ---    | ---         |
| value | String | 值          |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 1906](/src/branch/master/public/js/cell-widget.js#L1906)

##### Returns:
- Type: String

#### selectItem(item) → {[Cell.Filter](Cell.Filter)}

選擇 Item

##### Parameters:

| Name | Type    | Description |
| ---  | ---     | ---         |
| item | Element | item        |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 1917](/src/branch/master/public/js/cell-widget.js#L1917)

##### Returns:
- Type: [Cell.Filter](Cell.Filter)

### Type Definitions

#### onchange(item, value)

##### Parameters:

| Name  | Type    | Description |
| ---   | ---     | ---         |
| item  | Element | 選擇的 Item |
| value | String  | 選擇的值    |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 1877](/src/branch/master/public/js/cell-widget.js#L1877)