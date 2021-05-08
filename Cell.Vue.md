# Class: Vue

## [Cell](Cell).Vue(options)

#### new Cell.Vue(options)
Cell 平台客製化擴充 Vue 構造器，具體選項參考 Vuejs

掛載後（mounted ）執行的操作：
* $c.setupFlink
* Bootstrap tooltip 渲染
* $c.setTitle(true)
* $c.stackSticky();