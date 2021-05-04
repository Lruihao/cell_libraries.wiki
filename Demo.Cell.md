# setTitle
CellJS會自動抓一次'.cell-mod-title'的內容作為網頁的副標題，標題格式為`"{Module Title} - {Platform Name}"`，例如：`"聊天室 - TEST PLAT"`。
> 注意: 動態填充 cell-mod-tile 後需要自己抓一次。
## Demo1
```js
$c.ajax.get({
  'url': 'url',
  'data': data,
  'success': function(respone){
    $c.dataTo('.Cell-mod-title',respone.name);
    $c.setTitle();
  }
})
```
## Demo2
也可以帶入參數設置自定義的標題
```
$().ready(() => {
  $c.setTitle('炫酷的聊天室');
});
```

# setIcon
待完善...

# stackSticky
元件還沒被渲染(顯示)時使用是無效的，所有 element 產生完畢後再呼叫。
## Step

1. Add Class  
    在想要 sticky 的元件加上 BootStrap 的 `position-sticky` 類
2. Stack Sticky  
    在組件初始化後使用 `$c.stackSticky()`

> 注意：CSS中無需重複寫`top: 56px`這樣的定位值

## Demo
Dom
```html 
<div class="cell-tab-menu position-sticky"></div>
```
JS
```js
$().ready(function () {
  $c.p.initStoreTab();
});

$c.p = new function () {

  /**
   * 初始化tab
   */
  this.initStoreTab = function () {
    $c.stackSticky(); //Stack Sticky
    $c.p.storeTab = new Cell.Tab({
      'replaceTo': '.Cell-tab-menu',
      'defaultTab': 'in-store',
      'tabs': [{
          'label': '已入庫',
          'target': 'in-store',
          'init': function () {
            $c.p.inStore.init();
          },
          'onshow': function () {
            $c.p.inStore.grid.setQuery();
          }
        }, {
          'label': '待入庫',
          'target': 'un-store',
          'init': function () {
            $c.p.unStore.init();
          },
          'onshow': function () {
            $c.p.unStore.grid.setQuery();
          }
        }]
    });
  };
};
```

# createFieldUser
`$c.createFieldUse` 搭配 class `.field-user`
```js
...
{
  'name': 'name',
  'label': '創建人',
  'className': 'field-user',
  'formatter': function (item, col, name) {
    return $c.createFieldUser({
      'name': name,
      'account': this.getItemData(item, 'account'),
      'ip': this.getItemData(item, 'ip')
    }, this.getItemData(item, 'create_dt'));
  }
...
```

# more
更多Cell方法及詳細參數請參考[<Cell\>](Cell)