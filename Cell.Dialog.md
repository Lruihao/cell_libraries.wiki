# Class: Dialog

## [Cell](Cell).Dialog(options)
#### new Dialog(options)
Cell.Dialog.  
不建議同時顯示兩個以上的 Dialog 會造成使用者體驗不佳

##### Parameters:
| Name   | Type   | Description |
| ---    | ---    | ---         |
| option | Object | 初始化設置 ([Properties](#properties)) |

###### Properties
| Name         | Type     | Attributes   | Default | Description |
| ---          | ---      | ---          | ---     | ---         |
| appendTo     | String   | \<optional\> | '.Cell-main-containe' | dialog的父節點 |
| className    | String   | \<optional\> || dialog的class name |
| title        | String   | \<optional\> | null | 標題 (為 null時不顯示標題) |
| replaceTo    | String   | \<optional\> || 取代節點 (可將已存在的 HTML 直接轉換成 Dialog) |
| iconClass    | String   | \<optional\> || dialog 的 icon class |
| faicon       | String   | \<optional\> || font awesome icon，參考 font awesome |
| content      | String   | \<optional\> || dialog 的內容 |
| buttons      | Array.\<[Cell.Dialog.button](#button)\> | \<optional\> || 按鈕 |
| events       | Array.\<[Cell.Dialog.event](#event)\> | \<optional\> || 事件 |
| backdrop     | String \| Boolean | \<optional\> | 'static' | Bootstrap's Modal.backdrop |
| onshowbefore | function | \<optional\> || 當 Dialog 顯示前的handler |
| onshow       | function | \<optional\> || 當 Dialog 顯示後的handler |
| onclose      | function | \<optional\> || 當 Dialog 關閉後的handler |

> Version: 1.0.0  
> Author: danny.yang  
> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 214](/src/branch/master/public/js/cell-widget.js#L214)

### Methods
#### hide()
關閉 Dialog

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 368](/src/branch/master/public/js/cell-widget.js#L368)

#### render(option) → {[Cell.Dialog](Cell.Dialog)}
更新 Dialog

##### Parameters:
| Name   | Type   | Description |
| ---    | ---    | ---         |
| option | Object | 選項 ([Properties](#properties-1))，當不帶入任何值時以初始化設置為主 |

###### Properties
| Name         | Type   | Attributes   | Description              |
| ---          | ---    | ---          | ---                      |
| title        | String | \<optional\> | 標題                     |
| iconClass    | String | \<optional\> | icon's className in HTML |
| faicon       | String | \<optional\> | fontAwesome icon         |
| content      | String | \<optional\> | 內容                     |
| contentClass | String | \<optional\> | 內容的 className in HTML |
| events       | Array.\<[Cell.Dialog.event](#event)\> | \<optional\> | 事件設定 |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 323](/src/branch/master/public/js/cell-widget.js#L323)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

#### setContent(content<sub>*opt*</sub>) → {[Cell.Dialog](Cell.Dialog)}
設定內容

##### Parameters:
| Name    | Type   | Attributes   | Description |
| ---     | ---    | ---          | ---         |
| content | String | \<optional\> | 內容        |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 269](/src/branch/master/public/js/cell-widget.js#L269)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

#### setContentClass(contentClass<sub>*opt*</sub>) → {[Cell.Dialog](Cell.Dialog)}
設定內容Class

##### Parameters:
| Name         | Type   | Attributes   | Description |
| ---          | ---    | ---          | ---         |
| contentClass | String | \<optional\> | 內容的 className in HTML |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 280](/src/branch/master/public/js/cell-widget.js#L280)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

#### setEvents(events<sub>*opt*</sub>) → {[Cell.Dialog](Cell.Dialog)}
設定事件

##### Parameters:
| Name   | Type | Attributes | Description |
| ---    | ---  | ---        | ---         |
| events | Array.\<[Cell.Dialog.event](#event)\> | \<optional\> | 事件設定 |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 291](/src/branch/master/public/js/cell-widget.js#L291)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

#### setIcon(iconClass<sub>*opt*</sub>, faicon<sub>*opt*</sub>) → {[Cell.Dialog](Cell.Dialog)}
設定 Dialog icon

##### Parameters:
| Name      | Type   | Attributes   | Description |
| ---       | ---    | ---          | ---         |
| iconClass | String | \<optional\> | icon's className in HTML |
| faicon    | String | \<optional\> | font-awesome's icon |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 311](/src/branch/master/public/js/cell-widget.js#L311)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

#### setTitle(title) → {[Cell.Dialog](Cell.Dialog)}
設定標題

##### Parameters:
| Name  | Type   | Description |
| ---   | ---    | ---         |
| title | String | 標題        |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 258](/src/branch/master/public/js/cell-widget.js#L258)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

#### show(option) → {[Cell.Dialog](Cell.Dialog)}
顯示 Dialog

##### Parameters:
| Name   | Type   | Description |
| ---    | ---    | ---         |
| option | Object | 選項 ([Properties](#properties-2))，當不帶入任何值時以初始化設置為主 |

###### Properties
| Name         | Type   | Attributes   | Default | Description |
| ---          | ---    | ---          | ---     | ---         |
| title        | String | \<optional\> || 標題 |
| iconClass    | String | \<optional\> || icon's className |
| faicon       | String | \<optional\> || font-awesome's icon |
| content      | String | \<optional\> || 內容 |
| contentClass | String | \<optional\> || 內容的 className in HTML |
| events       | Array.\<[Cell.Dialog.event](#event)\> | \<optional\> || 事件設定 |
| backdrop     | String \| Boolean | \<optional\> | 'static' | Bootstrap's Modal.backdrop |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 345](/src/branch/master/public/js/cell-widget.js#L345)

##### Returns:
- Type: [Cell.Dialog](Cell.Dialog)

### Type Definitions
#### button
按鈕物件

##### Type:
- Object

##### Properties:
| Name      | Type     | Attributes   | Default | Description |
| ---       | ---      | ---          | ---     | ---         |
| type      | String   | \<optional\> |         | bootstrap button class |
| faicon    | String   | \<optional\> |         | font-awesome icon class |
| className | String   | \<optional\> |         | class in html |
| label     | String   | \<optional\> |         | 按鈕標籤 |
| attrs     | Object   | \<optional\> |         | attr in html |
| onclick   | function | \<optional\> |         | click handler |
| dismiss   | Boolean  | \<optional\> | true    | 點擊按鈕之後是否關閉Dialog |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 196](/src/branch/master/public/js/cell-widget.js#L196)

#### event
事件物件

##### Type:
- Object

##### Properties:
| Name     | Type     | Description     |
| ---      | ---      | ---             |
| selector | String   | 選擇器          |
| event    | String   | 事件            |
| handler  | function | event's handler |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 207](/src/branch/master/public/js/cell-widget.js#L207)