## 1、forEach，map可以跳出循环吗？
![image](https://github.com/user-attachments/assets/8e4f953f-136a-4cd7-96ad-d36ff4749818)  
官网文档链接：https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach  

答案：可以，通过抛出异常终止循环。因为它们都是高阶函数，对每个元素执行指定的回调函数。异常可以终止，但是不推荐作为常规的终止方式，every和some可以终止。

## 2、是否能捕获异常？
```
try {
  setTimeout(() => {
    throw Error("error");
  });
} catch (error) {
  console.log(`error`, error);
}
```  
答案：不能。try catch只能捕获同步代码抛出的异常，这里try catch先进入执行栈执行，再从异步任务队列里面取出setTimeout到执行栈里面执行，此时已经无法通过try catch捕获异常。必须在异步回调内部进行异常处理。

## 3、实现add(1,2,3)，add(1,2)(3),add(1)(2)(3)函数的实现。
高阶函数和函数柯里化的区别？  
* 高阶函数（Higher-order-function）：一个函数或者多个函数作为参数、或者返回一个函数。  
* 函数柯里化(function-currying)：currying又称部分求值。一个currying的函数首先会接受一些参数，接受了这些参数之后，该函数并不会立即求值，而是继续返回另外一个函数，刚才传入的参数在函数形成的[闭包]中被保存起来。待到函数被真正需要求值的时候，之前传入的所有参数都会被一次性用于求值。


## 4、如何实现两个页面之间的通信？
* 使用localStorage
* 使用BroadcastChannel
* 使用webscoket（可以跨浏览器、跨设备）

