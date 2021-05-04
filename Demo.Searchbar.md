# init Searchbar
```js
let {searchbarName} = new Cell.Searchbar({
    replaceTo: '',
    changeUrl: '',
    placeholder: '',
    onchange: function () {
       
    },
    oncomplete: function (query) {
      $c.p.gridPrize.setQuery(query);
    }
});
```
- {searchbarName}:searchBar名稱
- replaceTo:建立在已存在的節點
    - Type:Selector
    - Attributes:<optional>
- changeUrl:是否改變網址
    - Type:Boolean
    - Attributes:<optional>
    - Default:false
- placeholder:placeholder in HTML
    - Type:String
    - Attributes:<optional>
- onchange:輸入時的 handler
    - Type:function
    - Attributes:<optional>
- oncomplete:送出時的 handler
    - Type:function
    - Attributes:<optional>

# Methods
## setRequired()
```js
{searchbarName}.setRequired(required); //設定是否必填
```
- required:是否必填
    - type:Boolean

## setValue(propose)
```js
{searchbarName}.setValue(propose); //修改值
```
- propose:需符合建議
    - type:Object
- 更多Searchbar屬性方法請參考[<Cell.Searchbar>](Cell.Searchbar)