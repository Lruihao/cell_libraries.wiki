# Class: Message
## [Cell](Cell).Message()

#### new Message()

Cell.Message. updated on 2019/5/2.
Cell.Message 已經實體化於 $c.message

> Version: 1.0.0  
> Author: Lruihao 

### Methods

#### hide() → {[Cell.Message](Cell.Message)}

隱藏訊息框

##### Returns:

Type: 
- [Cell.Message](Cell.Message)

#### setLabel(label) → {[Cell.Message](Cell.Message)}

設定按鈕標籤

##### Parameters:

| Name| Type | Description|
|   --- |    --- |  ---   |
| label | String | 標籤    |

##### Returns:

Type: 
- [Cell.Message](Cell.Message)

#### show(option) → {[Cell.Message](Cell.Message)}

顯示訊息框

##### Parameters:

| Name| Type |Description|
| --- | --- | --- |
| option | Object | 顯示選項 (more see [Cell.Dialog#show](Cell.Dialog#show-option-Cell-dialog-wiki-Cell-dialog)) <br/> [Properties](#properties-1) |

##### Properties

| Name | Type| Attributes | Default | Description|
| --- | --- | --- | --- | --- |
| type     | String Number| \<optional\> |       | 訊息框類型 (\<warning\>, \<success\>, \<info\>) |
| label    | String       | \<optional\> | 'OK'  | 按鈕標籤                         |
| ok       | function     | \<optional\> |       | 按下確認時的handler              |
| noButton | Bool         | \<optional\> | false | 不顯示按鈕                       |

##### Returns:

Type: 

- [Cell.Message](Cell.Message)