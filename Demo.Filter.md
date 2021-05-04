# init Filter
```js
let {filterName} = new Cell.Filter({
  appendTo: '',
  url:'',
  name: '',
  changeUrl: false/true,
  label: '',
  default: '',
  option: [],
  onchange: function () {
  
  }
});
```
- {filterName}: filter名稱
- appendTo: 放在已存在的節點之下
    - Type: Selector
    - Attributes: <optional>
- url: 選項來源 (回傳的格式與options相同)
    - Type: String
    - Attributes: <optional>
- name: 參數名稱
    - Type: String
    - Default: 'f'
    - Attributes: <optional>
- changeUrl: 是否改變 URL
    - Type: Boolean
    - Default: false
    - Attributes: <optional>
- label: 標籤名稱
    - Type: String
    - Attributes: <optional>
- default: 預設值
    - Type: String
    - Attributes: <optional>
- option: 選項
    - Type: Array
    - Attributes: <optional>
- onchange: 值改變時的 handler
    - Type: function
    - Attributes: <optional>

# Methods
## getItemLabel()
```js
{filterName}.getItemLabel(value); //取得 Item 的Label
```
- value:值
    - type:String

## selectItem()
```js
{filterName}.selectItem(item); //選擇 Item
```
- item:item
    - type:Element
更多Filter屬性方法請參考[<Cell.Filter>](Cell.Filter)

# Demo
## 改變 URL，無默認值
默認值設定：GET 參數，且需配合 Grid 初始化時設定 `query`, `'cid': $c.querystring('cid')`
```js
/**
 * 建立Fliter篩選器
 * @returns {$c.p}
 */
this.initFilter = () => {
  new Cell.Filter({
    'url': $c.router('/cats/names'),
    'appendTo': '.cell-grid-toolbar .left',
    'name': 'cid',
    'label': '分類',
    'changeUrl': true,
    'default': $c.querystring('cid'),
    'onchange': function (item, value) {
      $c.p.gridAnn.setQuery({
        'cid': value
      });
    }
  });
  return this;
};
```
## 改變 URL，有默認值
默認值設定：GET 參數 || 默認值，且需配合 Grid 初始化時設定 `query`, `'status': $c.querystring('status') || '0'`
```js
/**
 * 狀態 filter 
 */
this.initFilterOrder = () => {
  this.billsFilter = new Cell.Filter({
    'appendTo': '.bills-filter',
    'label': '狀態',
    'name': 'status',
    'changeUrl': true,
    'default': $c.querystring('status') || '0',
    'option': {
	  '0': '未請款',
	  '1': '已請款',
	  'null': '全部'
    },
    'onchange': function (item, status) {
  	  $c.p.bGrid.setQuery({
  	    'status': status
  	  });
    }
  });
};
```