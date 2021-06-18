# cell-document
> 用於自動獲取文檔標題，生產目錄，達到統一模組文檔風格的目的。

## Standard
* 幫助文檔基本構成
  1. 引用 `cell-document` 組件 `JS&CSS`
  2. 幫助按鈕
     1. 統一放在模組工具列 `cell-toolbar` 中
     2. Icon：`fad fa-question`
     3. 靠最右側 (無論右上方有幾個按鈕，幫助按鈕統一在最右側)
  3. 文檔容器 `<div class="cell-document"></div>`
* 使用最單純的 HTML 語義化標籤，[常用 HTML 標籤](https://developer.mozilla.org/zh-TW/docs/Web/HTML)，**禁止使用 CSS/Style, 原則上不套用 Bootstrap 的 Class**

## Usage
Import required scripts and stylesheets:
```html
<link href="../cell_libraries/css/cell-document.css?v=1.0.0" rel="stylesheet" type="text/css"/>
<script src="../cell_libraries/js/cell-document.js?v=1.0.0" type="text/javascript"></script>
```
Setup HTML:
```html
<!--write document in container '.cell-document'-->
<div class="cell-document">
    <!--write document here-->
</div>
```

## Example

```html
<!--Step1: 引入組件-->
<link href="../cell_libraries/css/cell-document.css?v=1.0.0" rel="stylesheet" type="text/css"/>
<script src="../cell_libraries/js/cell-document.js?v=1.0.0" type="text/javascript"></script>

<!--模組工具列-->
<div class="cell-toolbar">
  <div class="btn-group float-left" role="group">
    <a class="btn btn-light f" href="tasks">
      <i class="fad fa-list"></i>
      Tasks
    </a>
  </div>
  <div class="btn-group float-right" role="group" data-toggle="tooltip" title="幫助">
    <a class="btn btn-light disabled">
      <i class="fad fa-question-circle"></i>
    </a>
  </div>
</div>

<!--模組標題，不寫則由組件生成-->
<h1 class="cell-mod-title">CRON 幫助</h1>

<!--Step2: '.cell-document' 包裹文檔內容-->
<div class="cell-document">
  <!--Step3: 寫文檔-->
    
  <h1>運作模式</h1>
  <ol>
    <li>CRON 是當有任一請求發生時，即會執行應該執行的例行性任務 (已經超過下次執行時間)。</li>
    <li>即任務會夾帶在使用者的請求中同時執行，當沒有任何請求發生時，就不會執行任何任務。</li>
    <li>為了給予使用者最佳體驗，每次請求最多執行一個 CRON 任務。</li>
  </ol>
  <h1>限定執行</h1>
  <p>限定執行指的是只能透過<a href="handler/limited" target="_blank">限制執行頁面</a>執行的日常任務，必須搭配作業系統來定時發送請求執行限定執行的任務。主要用來避免大型的例行性日常工作在一般使用者訪問時被執行，導致使用者體驗不佳。</p>
  <h1>使用情境</h1>
  <ul>
    <li><span class="text-success font-weight-bolder">適合於普通 CRON 任務：</span>例行性的小型日常工作</li>
    <ol>
      <li>執行時間需要較短的例行性日常工作</li>
      <li>如：計算統計值、刪除歷史數據</li>
    </ol>
    <li><span class="text-danger font-weight-bolder">適合於限定執行 CRON 任務：</span>例行性的大型日常工作</li>
    <ol>
      <li>執行時間需要較長的例行性日常工作</li>
      <li>會造成使用者發起的請求大量被占用在執行例行性任務，而無法快速反應使用者原本目的的請求，導致使用者體驗不佳。</li>
      <li>如：同步資料</li>
    </ol>
  </ul>
  <h1>任務的新增與移除</h1>
  <ul>
    <li>新增、修改任務</li>
    <ol>
      <li>模組安裝/升級時，搭配安裝服務提供器 (SetupProvider) 與 CRON API 新增/修改/刪除任務。</li>
      <li>新增時，當 module Id 與 function name 相同時，就會修改該任務。</li>
    </ol>
    <li>停用任務</li>
    <p>模組移除時，系統會自動停用該模組的相關 CRON 任務。</p>
  </ul>
  <h1>常見問題 <small>FAQ</small></h1>
  <ul>
    <li>CRON 任務在執行後，被自動停用</li>
    <p>該 CRON 任務執行過程中發生錯誤，就會被系統自動停用。開發人員可以查看任務執行日誌、<a href="../system_log/index" class="fast-link">系統錯誤日誌</a>追蹤問題原因。</p>
  </ul>
    
</div>
```