1. css实现两列布局， 要求：1）右侧固定宽度，左侧自适应屏幕宽度；2）左右两列等高布局；3）左右两列的高度要求最小200px

2. 如何获取当前元素距离左上角的坐标

    > [用Javascript获取页面元素的位置](http://www.ruanyifeng.com/blog/2009/09/find_element_s_position_using_javascript.html)

3. BOM是什么？列举你知道的BOM对象
    > 1. 浏览器对象模型，用于访问浏览器功能
    > 2. window( open setInterval setTimeout frames ) location( href port )


4. 块级元素和内联元素的区别？列举常用的块级元素和内联元素

    > * 块级元素：在文档流中默认占据整行位置，盒模型有效（div p ul li）
    > * 内联元素：在文档流中一行可以展示多个，盒模型无效（span label a img）

5. 我们提升前端加载性能通常采用以下手段，请分别说明为什么采用这些手段

    > 1. 静态资源合并
    > 2. 静态资源通过CDN加载，并采用多域名
    > 3. 采用HTTP缓存机制
    > 4. 除以上几点外，你所使用的其他手段还有哪些？
    >> * 减少网络请求
    >> * css 文件头，js文件尾
    >> * 静态文件压缩
    >> * css js异步加载
                
6. 请说出

    ```js
    if([] == false) {console.log(1)}; 
    if({} == false) {console.log(2)}; 
    if([]) {console.log(3)}
    ```
    > 1, , 3

7. 事件模型中，事件响应函数的event变量中的currentTarget与target的区别是什么？

    > * currentTarget: 绑定事件的对象
    > * target: 响应事件对象

8. 请解释xss与csrf分别是什么？两者有什么关系？如何防御？

9. 请解释『函数节流』的概念及其作用，并编写一个方法实现函数节流的功能。

10. 请用算法实现，从给定的无序，不重复的数组A中，取出N个数，使其相加和为M，并给出算法的时间/空间复杂度