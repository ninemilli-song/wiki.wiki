# 函数对象 & 普通对象

函数对象：

> 通过 new Function() 创建
> ex: Object\Function\function(){}

普通对象：

其余都为普通对象

# 定律

## 定律 1

> 每个对象都有 __proto__ 属性，但只有函数对象才有 prototype 属性

## 定律 2

> 在默认情况下，所有的原型对象都会自动获得一个 constructor（构造函数）属性，这个属性（是一个指针）指向 prototype 属性所在的函数

```js
Person.prototype.constructor == Person
```

## 定律 3

> 原型对象（Person.prototype）是 构造函数（Person）的一个实例

```js
var A = new Person();
Person.prototype = A;
```

## 定律 4

* 对象的 __proto__ 内置属性，用于指向创建它的构造函数的原型对象
* 所有函数对象 __proto__ 都指向 Function.prototype，它是一个空函数（Empty function）

```js
person1.__proto__ == Person.prototype
```

## 定律 5

* Function.prototype.__proto__ === Object.prototype

分析：
```
> Function.prototype === new Function()                   //定律3
> Function.prototype.__proto__ === Function.prototype     //定律4
// 但是现在指向了自己，没有意义，js中万物皆对象，所以Function.prototype.__proto__指向Object.prototype，即：
> Function.prototype.__proto__ === Object.prototype

## 定律 6

* Object.prototype.__proto__ === null

# 实例

## 实例 1

```js
var obj = {name: 'jack'}
var arr = [1,2,3]
var reg = /hello/g
var date = new Date
var err = new Error('exception')

// 定律 4
console.log(obj.__proto__ === Object.prototype) // true
console.log(arr.__proto__ === Array.prototype)  // true
console.log(reg.__proto__ === RegExp.prototype) // true
console.log(date.__proto__ === Date.prototype)  // true
console.log(err.__proto__ === Error.prototype)  // true
```

## 实例 2

```js
function Person(name) {
  this.name = name;
}
var p = new Person('jack')
// 定律 4
console.log(p.__proto__ === Person.prototype) // true
```

## 实例 3

```js
function Person(name) {
    this.name = name
}
// 修改原型
Person.prototype.getName = function() {}
var p = new Person('jack')
// 定律 4
console.log(p.__proto__ === Person.prototype)             // true
// 定律 2 p.constructor === Person
console.log(p.__proto__ === p.constructor.prototype)      // true    
```

## 实例 4

```js
function Person(name) {
    this.name = name
}
// 重写原型
Person.prototype = {
    getName: function() {}
}
var p = new Person('jack')
// 定律 4 
console.log(p.__proto__ === Person.prototype) // true
// p.construcor === Object
// Object.prototype === {}
// Person.prototype === { getName: function() }
console.log(p.__proto__ === p.constructor.prototype) // false
```

# 参考：

[JS 原型与原型链1](https://www.jianshu.com/p/dee9f8b14771)

[JS 原型与原型链2](https://www.jianshu.com/p/652991a67186)

[JS 原型与原型链3](https://www.jianshu.com/p/a4e1e7b6f4f8)