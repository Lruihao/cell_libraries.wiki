# Tooltip
Cell.Tooltip 已經實體化於 $c.tooltip

## 適用場景
沒有操作反饋或者使用 Message 組件反饋訊息的，都改用 Tooltip 組件，例如：

- `success`: 新增成功，修改成功，刪除成功等
- `warning`: 某個詳情頁面不存在時(e.g. GET ./ann/19999)，重定向跳轉后，使用 tooltip 提示
- `info`: 系統使用引導性用語、友情提示等
- `error`: ajax 請求失敗，error function 提示不需要用戶確認的訊息

> 注：錯誤反饋等需要確認的訊息還是使用Message組件

## show()
```js
$c.Tooltip.show({
  'className': '',
  'type': '',
  'content': ''
});
```
- className: Tooltip's className in HTML
    - Type: String
    - Attributes: \<optional\>
    - Default: 'alert-light'
- type: Tooltip類型 ('warning', 'success', 'info', 'error')
    - Type: String | Number
    - Attributes: \<optional\>
- content: Tooltip內容
    - Type: String
    - Attributes: \<optional\>

## hide()
```js
{Tooltip_name}.hide(); //隱藏Tooltip 
```
- 更多 Tooltip 屬性方法請參考[\<Cell.Tooltip\>](Cell.Tooltip)