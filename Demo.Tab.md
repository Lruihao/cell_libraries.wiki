# init Tab
```js
let {tab_name} = new Cell.Tab({
  appendTo: '',
  defaultTab: '',
  tabs: [{
      label: '',
      target: '',
      onshow: function () {
         
      },
      init: function () {
         
      }
    }, {
      label: '',
      target: ''
    }]
});
```
- appendTo：添加到已存在的節點下
    - Type:Selector
    - Attributes:<optional>
- defaultTab：預設顯示的 tab ID
    - Type:String
    - Attributes:<optional>
- tabs：tab選項組
    - Type:Array
    - Attributes:<optional>
        1. label：標籤名稱
            - Type:String
            - Attributes:<optional>
        1. target：目標ID
            - Type:String
            - Attributes:<optional>
        1. onshow：顯示時的handler
            - Type:function
            - Attributes:<optional>
        1. init：初始化的handler
            - Type:function
            - Attributes:<optional>

# Methods
## show()
```js
{tab_name}.show(target); //顯示Tab 或者 tabview 中的錨點
```
監聽tab內的錨點跳轉
```
$('#prizes-list,#prizes-used').find('a[href*="#"]').on('click', function () {
    $c.p.prizeTab.show($(this).attr('href'));
  });
```
- tabId:Tab ID
    - type:String
- 更多Tab屬性方法請參考[<Cell.Tab>](Cell.Tab)