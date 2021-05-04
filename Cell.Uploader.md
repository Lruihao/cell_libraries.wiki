# Class: Uploader

## [Cell](Cell).Uploader(options)

#### new Uploader(options)

Cell.Uploader.

##### Parameters:
| Name| Type | Description |
|     --- |    --- | --- |
| options | Object | 選項（[Properties](#properties)）|

###### Properties

| Name | Type | Attributes | Default | Description|
| --- | --- | --- | --- | --- |
| replaceTo     | String |   \<optional\>  |               | 取代到          |
| appendTo      | String |  \<optional\>   | document.body | 添加到某個節點下 |
| className     | String |  \<optional\>   |               | DOM Class name  |
| label         | String |  \<optional\>   |               | 上傳檔案的訊息   |
| dragLabel     | String |  \<optional\>   |               | 拖移檔案到此的訊息 |
| dragPanel     | String |  \<optional\>   |               | 可拖移的節點     |
| dragMessage   | String |  \<optional\>   |               | 拖移時提示訊息   |
| clearOnDrag   | String |  \<optional\>   |               | 拖移前清空表單   |
| name          | String |  \<optional\>   | files         | 變數名稱         |
| multiple      | Bool   |  \<optional\>   | false         | 是否允許多選檔案 |
| url           | String | \<optional\>    |               | 取得已存在的檔案URL |
| query         | Object |  \<optional\>   |               | 預設查詢 |
| uploadUrl     | String | \<optional\>    |               | 檔案上傳處理URL |
| disableRemove | String |  \<optional\>   |               | 刪除檔案處理URL |
| removeUrl     | String |  \<optional\>   |               | 刪除檔案處理URL |
| emptyMessage  | String |  \<optional\>   |               | grid 為空時的提示訊息 |
| fileTypeUrl   | String |  \<optional\>   |               | 取得允許上傳的副檔名URL |
| displaySize   | Bool   |  \<optional\>   | false         | 是否顯示檔案大小 |
| onuploaded    | [Cell.Uploader.onuploaded](#onuploaded-response) | \<optional\>  | | 檔案上傳完成時 |

> Version: 1.0.0  
> Author: Lruihao 

### Methods
#### reload()
重新載入

### Type Definitions
#### onuploaded(response)

##### Parameters:

| Name | Type | Description |
| --- | --- | --- |
| response | Object | 後臺回傳的訊息 |