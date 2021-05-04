# init Dialog
```js
let {dialogName} = new Cell.Dialog({
  replaceTo:'',
  className:'',
  title: '',
  content: '',
  buttons: {
    label: '',
    type: '',
    dismiss: '',
    onclick:function(){ 
   }
  },
  onclose: function () {
    
  },
  onshow:function() {
 
  }
});
```
- {dialogName}:dialog名稱
- replaceTo：取代節點 (可將已存在的 HTML 直接轉換成 Dialog)
    - Type:String
    - Attributes:<optional>
- className:dialog的class name
    - Type:String
    -Attributes:<optional>
- title:標題 (為 null時不顯示標題)
    - Type:String
    - Attributes:<optional>
    - Default:null
- content:dialog 的內容
    - Type:String
    - Attributes:<optional>
- buttons:按鈕
    - Type:Array
    -  Attributes:<optional>
        1. label:按鈕標籤
            - Type:String
            - Attributes:<optional>
        1. type：bootstrap button class
        1. dismiss：點擊按鈕之後是否關閉Dialog
            - Type:Boolean
            - Attributes:<optional>
            - Default:true
        1. type：bootstrap button class
            - Type:String
            - Attributes:<optional>
        1. onclick：click handler
            - Type:function
            - Attributes:<optional>
        6. 更多buttons屬性請參考[<Cell.Dialog.button>](Cell.Dialog#user-content-button)
- onclose:當 Dialog 關閉後的handler
    - Type:function
    - Attributes:<optional>
- onshow:當 Dialog 顯示後的handler
    - Type:function
    - Attributes:<optional>
- 更多Dialog屬性請參考[<Cell.Dialog>](Cell.Dialog)


# Methods
## show()
```js
{dialogName}.show(option); //顯示Dialog 
```
- option:當不帶入任何值時會以初始化設置為主
    - type:Object

## hide()
```js
{dialogName}.hide(); //隱藏Dialog
```

## setContent()
```js
{dialogName}.setContent(content); //設置Dialog內容
```
- content:內容
    - type:String

## setContentClass()
```js
{dialogName}.setContentClass(contentClass); //設置Dialog Class
```
- contentClass:內容的 className in HTML
    - type:String
    - Attributes:<optional>
- 更多Dialog方法請參考[<Cell.Dialog>](Cell.Dialog)
