# Class: Vue

## [Cell](Cell).Vue(options)

#### new Cell.Vue(options)
Cell 平台客製化擴充 Vue 構造器，具體選項參考 Vuejs

掛載後（mounted ）執行的操作：
* $c.setupFlink
* Bootstrap tooltip 渲染
* $c.setTitle(true)
* $c.stackSticky();

### Methods

#### initPage(parent<sub>***opt***</sub>)
Vue Dom 掛載後執行的初始化操作

##### Parameters:
| Name | Type    | Attributes   | Default | Description |
| :--: | :-----: | :----------: | :-----: | :---------- |
| parent | Element\|String | \<optional\> | '.cell-main-container' | CSS Selector or DOM |