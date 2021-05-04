# Class: Confirm

## [Cell](Cell).Confirm(options)
#### new Confirm(options)
Cell.Confirm. Cell.Confirm 已經實體化於 $c.confirm

##### Parameters:
| Name    | Type   | Description |
| ---     | ---    | ---         |
| options | Object | 初始化設置 ([Properties](#properties)) |

###### Properties:
| Name      | Type     | Attributes   | Description        |
| ---       | ---      | ---          | ---                |
| replaceTo | Selector | \<optional\> | 取代已存在的節點     |
| appendTo  | Selector | \<optional\> | 添加到已存在的節點下 |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 737](/src/branch/master/public/js/cell-widget.js#L737)

### Methods

#### setButton(btnName, option) → {[Cell.Confirm](Cell.Confirm)}
設定按鈕

##### Parameters:
| Name    | Type                             | Description      |
| ---     | ---                              | ---              |
| btnName | String                           | 按鈕 (ok, cancel) |
| option  | [Cell.Confirm.Button](#button) | 按鈕設定          |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 761](/src/branch/master/public/js/cell-widget.js#L761)

##### Returns:
- Type: [Cell.Confirm](Cell.Confirm)

#### show(option) → {[Cell.Confirm](Cell.Confirm)}   
顯示確認框

##### Parameters:
| Name   | Type   | Description                                                  |
| ------ | ------ | ------------------------------------------------------------ |
| option | Object | 顯示選項 (more see [Cell.Dialog#show](Cell.Dialog#parameters-7))<br>[Properties](#properties-1) |

######  Properties:
| Name   | Type                            | Attributes   | Description    |
| ---    | ---                             | ---          | ---            |
| type   | String \| Number                | \<optional\> | 訊息框類型 ('warning', 'success', 'info') |
| ok     | [Cell.Confirm.Button](#button) | \<optional\> | OK 按鈕設定     |
| cancel | [Cell.Confirm.Button](#button) | \<optional\> | Cancel 按鈕設定 |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 796](/src/branch/master/public/js/cell-widget.js#L796)

##### Returns:
- Type: [Cell.Confirm](Cell.Confirm)

### Type Definitions

#### Button
##### Properties:
| Name      | Type     | Attributes   | Default | Description             |
| ---       | ---      | ---          | ---     | ---                     |
| label     | String   | \<optional\> | 'OK'    | 按鈕名稱                 |
| faicon    | String   | \<optional\> |         | Font-awesome's icon      |
| type      | String   | \<optional\> |         | Bootstraps's Button type |
| autoFocus | Boolean  | \<optional\> |         | 是否自動 focus 按鈕       |
| click     | function | \<optional\> |         | 按下 OK 後的 handler      |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 729](/src/branch/master/public/js/cell-widget.js#L729)