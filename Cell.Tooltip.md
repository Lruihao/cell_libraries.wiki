# Class: Tooltip
## [Cell](Cell).Tooltip(option)
#### new Tooltip(option)
Tooltip 組件主要用於一些較不重要的提示訊息，會自動關閉，不需要使用者做確認。  
Cell.Tooltip. 已經在 2.0.22 實體化於 $c.tooltip，不建議再自己實體化

##### Parameters:
| Name    | Type   | Description      |
| :------ | :----: | :--------------- |
| option | Object | 選項([Properties](#properties)) |

###### Properties
| Name         | Type      | Attributes   | Default       | Description         |
| :----------- | :-------: | :----------- | :------------ | :------------------ |
| appendTo     | Selector  | \<optional\> | 'body'        | 父節點              |
| className    | String    | \<optional\> | 'alert-light' | className in HTML   |
| iconClass    | String    | \<optional\> |               | icon's className    |
| faicon       | String    | \<optional\> |               | fontAwesome icon    |
| content      | String    | \<optional\> |               | tooltip's content   |
| contentClass | String    | \<optional\> |               | content's className |
| closeable    | Boolean   | \<optional\> | true          | 是否可關閉          |
| delay        | Number    | \<optional\> | 3000          | 延遲時間 單位ms     |

> Version : 1.0.0  
> Author  : Lruihao  

### Methods
#### show(option) → {[Cell.Tooltip](Cell.Tooltip)}
顯示 Tooltip

##### Parameters:
| Name    | Type   | Description      |
| :------ | :----: | :--------------- |
| option | Object | 選項([Properties](#properties-1)) |

###### Properties
| Name         | Type           | Default       | Description         |
| :----------- | :------------: | :------------ | :------------------ |
| className    | String         | 'alert-light' | className in HTML   |
| iconClass    | String         |               | icon's className    |
| type         | String\|Number |               | faicon 類型,預設('warning','info','success','error') |
| faicon       | String         |               | fontAwesome icon    |
| content      | String         |               | tooltip's content   |
| contentClass | String         |               | content's className |
| closeable    | Boolean        | true          | 是否可關閉          |
| delay        | Number         | 3000          | 延遲時間 單位ms     |

##### Returns:

Type  
- [Cell.Tooltip](Cell.Tooltip)

#### hide() → {[Cell.Tooltip](Cell.Tooltip)}
隱藏 Tooltip

##### Returns:

Type  
- [Cell.Tooltip](Cell.Tooltip)

#### find(selector) → {Element}
找尋元件

##### Parameters:
| Name         | Type           | Default       | Description     |
| :----------- | :------------: | :------------ | :-------------- |
| selector     | Selector       |               | 選擇器          |

##### Returns:

Type  
- Element

#### setClassName(className) → {[Cell.Tooltip](Cell.Tooltip)}
設置 Tooltip 類名，建議搭配 bootstrap alert 樣式使用。

##### Parameters:
| Name         | Type           | Default       | Description         |
| :----------- | :------------: | :------------ | :------------------ |
| className    | String         | 'alert-light' | className in HTML   |

##### Returns:

Type  
- [Cell.Tooltip](Cell.Tooltip)

#### setContent(content) → {[Cell.Tooltip](Cell.Tooltip)}
設定內容

##### Parameters:
| Name         | Type           | Default       | Description         |
| :----------- | :------------: | :------------ | :------------------ |
| content      | String         |               | tooltip's content   |

##### Returns:

Type  
- [Cell.Tooltip](Cell.Tooltip)

#### setContentClass(content) → {[Cell.Tooltip](Cell.Tooltip)}
設定內容Class

##### Parameters:
| Name         | Type           | Default       | Description         |
| :----------- | :------------: | :------------ | :------------------ |
| contentClass | String         |               | content's className |

##### Returns:

Type  
- [Cell.Tooltip](Cell.Tooltip)

#### setIcon(content) → {[Cell.Tooltip](Cell.Tooltip)}
設定 Tooltip icon

##### Parameters:
| Name         | Type           | Default       | Description         |
| :----------- | :------------: | :------------ | :------------------ |
| iconClass    | String         |               | icon's className    |
| faicon       | String         |               | fontAwesome icon    |

##### Returns:

Type  

- [Cell.Tooltip](Cell.Tooltip)