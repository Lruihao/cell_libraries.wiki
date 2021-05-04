# Class: SingleUploader
## [Cell](Cell).SingleUploader(options)

#### new SingleUploader(options)

Cell.SingleUploader.

##### Parameters:
| Name    | Type   | Description      |
| :-----: | :----: | :--------------: |
| options | Object | 選項（[Properties](#properties)）|

###### Properties:
| Name         | Type     | Attributes   | Default | Description |
| ---          | ---      | ---          | ---     | ---         |
| replaceTo    | String   | \<optional\> || 取代節點 |
| appendTo     | String   | \<optional\> | document.body | 添加到某個節點下 |
| className    | String   | \<optional\> || DOM Class name |
| label        | String   | \<optional\> || 上傳檔案的訊息 |
| name         | String   | \<optional\> | 'files' | 變數名稱 |
| url          | String   | \<optional\> || 取得已存在的檔案URL |
| query        | Object   | \<optional\> || 預設查詢 |
| uploadUrl    | String   | \<optional\> || 檔案上傳處理URL |
| fileTypeUrl  | String   | \<optional\> || 取得允許上傳的副檔名URL |
| onuploaded   | [Cell.Uploader.onuploaded](Cell.Uploader#onuploaded-response) | \<optional\> || 檔案上傳完成時 |

> Version: 1.0.0  
> Author: Lruihao  
> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 2430](/src/branch/master/public/js/cell-widget.js#L2430)

### Methods

#### setInfo(msg)

設定訊息

##### Parameters:
| Name| Type   | Description|
| --- | ---    | ---        |
| msg | String | 訊息       |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 2455](/src/branch/master/public/js/cell-widget.js#L2455)

### Type Definitions
#### onuploaded(response)
##### Parameters:
| Name     | Type   | Description   |
| ---      | ---    | ---           |
| response | Object | 後臺回傳的訊息 |

> Source: [cell-widget.js](/src/branch/master/public/js/cell-widget.js), [line 2425](/src/branch/master/public/js/cell-widget.js#L2425)