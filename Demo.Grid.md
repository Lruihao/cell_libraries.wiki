# init Grid
```js
let {gridName} = new Cell.Grid({
  url: '',
  replaceTo: '',
  query: {

  },
  emptyMessage: '',
  pageDataCount: '',
  headerSticky: true,
  selector: true,
  identify: 'id',
  fields: [{
      name: 'id',
      label: '',
      hidden: ''
    }, {
      name: '',
      label: '',
      formatter: function (item, td, value) {

      }
    }],
  onselected: function (item) {

  },
  ondblclick: function (item) {

  }
});
```
- {gridName}:Grid名稱
- url:從後台取得資料的 URL
    - Type:String
    - Attributes:<optional>
- replaceTo:取代現有節點
    - Type:Selector
    - Attributes:<optional>
- query:預設的查詢條件
    - Type:Object
    - Attributes:<optional>
- emptyMessage:資料為空時的提示訊息
    - Type:String
    - Attributes:<optional>
    - Default:'No any more'
- pageDataCount:每頁資料數量 (不建議更改，數字越大會造成系統效能越差) false 為不採用分頁讀取
    - Type:Int
    - Attributes:<optional>
    - Default:15
- headerSticky:標題是否sticky
    - Type:Boolean
    - Attributes:<optional>
    - Default:true
- selector:item是否可通過checkbox選擇
    - Type:Boolean
    - Attributes:<optional>
    - Default:true
- identify:資料識別子 (當設定時，資料不能重複識別子)
    - Type:String
    - Attributes:<optional>
- fields:欄位設定
    - Type:Array
    - Attributes:<optional>
        1. name:欄位名
            - Type:String
            - Attributes:<optional>
        2. label:欄位標籤
            - Type:String
            - Attributes:<optional>
        3. hidden:是否隱藏欄位 (原 width: 'hidden' 已經棄用)
            - Type:Boolean
            - Attributes:<optional>
        4. formatter:格式化 handler
            - Type:Array
            - Attributes:<optional>
                1. item:目前所在 item
                    - Type:Element
                2. td:目前所在col
                    - Type:Element
                3. value:目前值
                    - Type:Element
        5. className:欄位額外的class
            - Type:String
            - Attributes:<optional> 
- onselected：選中資料列時的 handler
    - Attributes：<optional>
- ondblclick：雙擊資料列時的 handler
    - Attributes：<optional>

# Methods
## setQuery()
```js
{Grid_name}.setQuery(query); //設定查詢
```
- query:查詢條件
    - type:Object

## getSelectionVal()
```js
{Grid_name}.getSelectionVal(key); //取得選擇列的值
```
- key:欄位名稱
    - type:String

## removeItems()
```js
{Grid_name}.removeItems(ids); //透過ID 移除item
```
- ids:欄位data-id
    - type:Array
    - 
# Properties
## item disabled
設置資料列禁用選中功能
```
'onaddItem': function (item) {
  let statusId = Number(this.getItemData(item, 'status_id'));
  if (statusId === STATUS_DISABLED) { // 狀態為刪除狀態的資料列
    $(item).addClass('disabled'); //添加 Class '.disabled'
  }
},
```
更多 Grid 屬性方法請參考[<Cell.Grid>](Cell.Grid)
