# 去抖 debounce

概念

> 对于连续触发的事件只响应一次

场景：

> window resize事件，窗口改变会连续触发多次，造成没有必要的性能消耗。

实现思路：

> 使调用方法在**n毫秒**后执行，如果在这**n毫秒**内再次调用此方法则重新计算时间。

实现：

```js
/**
* 空闲控制 返回函数连续调用时，空闲时间必须大于或等于 idle，action 才会执行
* @param idle   {number}    空闲时间，单位毫秒
* @param action {function}  请求关联函数，实际应用需要调用的函数
* @return {function}    返回客户调用函数
*/
var debounce = function(idle, action) {
    var last;
    return function() {
        var ctx = this, args = arguments;
        clearTimeout(last);
        last = setTimeout(function() {
            action.apply(ctx, args);
        }, idle)
    }
}
```

# 节流 throttle

概念

> 对于连续触发的事件，以一定的时间间隔去执行

场景

> 实现拖拽时会连续触发mousemove事件，连续改变DOM会导致频繁的浏览器重排、重绘，造成很差的性能

实现思路：

> 预设一个**delay时间间隔**，如果当前触发时间与上一次时间的间隔超出**delay时间间隔**则执行，否则跳过

实现：

```js

/**
* 频率控制 返回函数连续调用时，action 执行频率限定为 次 / delay
* @param delay  {number}    延迟时间，单位毫秒
* @param action {function}  请求关联函数，实际应用需要调用的函数
* @return {function}    返回客户调用函数
*/
var throttle = function(delay, action) {
    var last = 0;
    return function() {
        var current = new Date();
        if(current - last > delay) {
            action.apply(this, arguments);
            last = curr;
        }
    }
}
```
