# Confirm show
> Cell.Confirm 已經實體化於 $c.confirm

```js
$c.confirm.show({
  type: '',
  content: '',
  ok: {
    label: '',
    autoFocus: '',
    click: function () {
 
    }
  },
  cancel: {
    click: function () {
 
    }
  }
});
```
- type:訊息框類型 ('warning', 'success', 'info')
- content:訊息框內容
- ok：OK 按鈕設定
    - Type:Array
    - Attributes:<optional>
        1. label:按鈕名稱
            - Type:String
            - Attributes:<optional>
            - Default:'OK'
        1. autoFocus:是否自動 focus 按鈕
            - Type:Booleam
            - Attributes:<optional>
        1. click:按下 OK 後的 handler
            - Type:function
            - Attributes:<optional>
- cancel:Cancel 按鈕設定
    - Type:Array
    - Attributes:<optional>
        1. click:按下cancel 後的 handler
            - Type:function
            - Attributes:<optional>
- 更多Confirm屬性方法請參考[<Cell.Confirm>](Cell.Confirm)