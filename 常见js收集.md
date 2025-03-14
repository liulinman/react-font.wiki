## 1、forEach，map可以跳出循环吗？
![image](https://github.com/user-attachments/assets/8e4f953f-136a-4cd7-96ad-d36ff4749818)  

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