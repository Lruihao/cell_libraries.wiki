> Cell.Message 是繼承於 [Cell.Dialog](Cell.Dialog)，預先設定相關選項，讓開發人員可以快速呼叫，主要用於取代 alert 的功能。

# Message
Cell.Message 已經實體化於 $c.message

## show()
```js
$c.message.show({
  type: '',
  content: '',
  ok: function () {
     
  }
});
```
- type:訊息框類型 ('warning', 'success', 'info')
    - Type:String | Number
    - Attributes:<optional>
- content:訊息框內容
    - Type:String
    - Attributes:<optional>
- ok:按下ok時的handler

## hide()
```
{message_name}.hide(); //隱藏Message 
```
- 更多Message屬性方法請參考[<Cell.Message>](Cell.Message)