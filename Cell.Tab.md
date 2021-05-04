# Class: Tab
## [Cell](Cell).Tab(options)

#### new Tab(options)
Cell.Tab

##### Parameters:
| Name| Type| Description|
|       --- |    --- |        --- |
| options   | Object | [Properties](#properties) |

###### Properties

| Name | Type | Attributes| Description|
| --- | --- | --- | --- |
| replaceTo   | Selector |  \<optional\> | 取代已存在的節點     |
| appendTo    | Selector | \<optional\>  | 添加到已存在的節點下 |
| defaultTab  | String   |  \<optional\> | 預設顯示的 tab ID   |
| tabs | Array.<[Cell.Tab.Tab](#tab)\> |  \<optional\> | tab |

> Version: 1.0.0.190123  
> Author: Lruihao 

### Methods
#### show(tabId) → {[Cell.Tab](Cell.Tab)}
顯示Tab
##### Parameters:
| Name| Type | Description |
|   --- |    --- |    --- |
| tabId | String | Tab ID |

##### Returns:
Type:
- [Cell.Tab](Cell.Tab)

### Type Definitions

#### Tab
##### Properties:
| Name      | Type      | Description    |
| ---       | ---       | ---            |
| label     | String    | 標籤名稱        |
| className | String    | 類名            |
| faicon    | String    | icon           |
| target    | String    | 目標ID          |
| onshow    | function  | 顯示時的handler |
| init      | function  | 初始化的handler |