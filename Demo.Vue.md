# init Vue
使用 `Cell.Vue` 代替 `Vue` 構造實例
```js
$c.p.vm = new Cell.Vue({
  'el': '#app-order',
  'data': order,
  'mounted': function () {
    $c.p.initTabOrder();
  },
  'methods': {
    'timeFormat': function (datetime) {
      return $c.timeFormat(datetime);
    }
  }
});
```