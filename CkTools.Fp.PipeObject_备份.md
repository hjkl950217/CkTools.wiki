## Pipe-Object-基于对象的管道
Pipe的含义:在当前对象后面执行附加的操作
在FP中，我觉得最有利于OOP的就是管道，不管你是if-else程序员还是设计带师，在设计代码时，程序的真正执行都是线性执行的。FP中的管道天然就是让逻辑线性执行，并且可以很好的对这个执行顺序增加和修改

下面介绍了与普通方式的区别:
| 方式 | 示例代码 | 区别 |
|------| - | - |
| 普通链式 | `client.Load(xx).Set(xx).GetResult()` | 需要提前在client中准备好对应方法，并且在设计时就需要考虑到链式，其他人不能修改 |
| Pipe | client.Load(xx).Pipe(t=>log(t.Msg)).Pipe(t=>t.Set(xx)).GetResult() | 不用提前定义准备，随用随`Pipe` |
|||
| 普通调用 | `client.Load(xx); client.Set(xx);` | 一个步骤一行代码,后续修改时及其容易在中间添加代码，导致真正的业务逻辑混杂在代码堆中 |
| Pipe | `client.Load(xx).Pipe(LogMsg).Pipe(t=>t.Set(xx)); //LogMsg为一个记录日志的方法` | 必须链式调用，代码即业务，`Pipe`中代码过长时会促使你拆分成独立方法 |




示例：

```
//复合同步版本
byte a = 0x63;//c的16进制
string result = a
	.Pipe(t => (int)t)//byte -> int
	.PipeIf(true, t => t + 1)//加1后变成100 d的asc码
    .Pipe(t => (char)t)//int -> char
    .Pipe(t => new char[1] { t })//char -> char[]
    .Pipe(t => new string(t));//char[] -> string
Assert.Equal("d", result);

//复合异步版本
byte a = 0x63;//c的16进制 99
Task<string> result = a
	.Pipe(t => (int)t)//byte -> int
    .PipeIf(true, t => t + 1)//加1后变成100 d的asc码
    .Pipe(t => Task.Run(() => t))
    .PipeAsync(t => (char)t)//int -> char
    .PipeAsync(t => new char[1] { t })//char -> char[]
    .PipeAsync(t => new string(t));//char[] -> string
result.Wait();
Assert.Equal("d", result.Result);
```

Pipe和其他变种(`PipeIf`,`TryPipe`,`PipeAsync`)... 都是在数据对象上直接的扩展方法，

举一个业务上的例子:
```
LeakageStatisticContext context = dto
	.Pipe(this.InitContext)
    .Pipe(this.InitResultList);
//这里完全可以直接链上处理步骤，随你喜好
context
	.Pipe(this.HandlerTotalUseWater)
	.PipeIf(dto.IncludeFreeUseWater,this.HandlerFreeUseWater)
```



Pipe-Object的API一览：
更推荐引用包之后直接在对象上面.方法出来，因为新增方法可能忘记更新文档

Try版本:异常兼容版本,用于委托执行异常时整体不报错

|函数名称|作用|
|--|--|
|Pipe|最基本的管道方法|
|PipeIf|当第一个参数为`true`时执行传递的委托|
|TryPipe|`Pipe`的`Try`版本|
|TryPipeIf|`Pipe`的`Try`+`If`版本|
|PipeAsync|`Pipe`的`Async`版本|
|PipeIfAsync|`Pipe`的`If`+`Async`版本|
|TryPipeAsync|`Pipe`的`Try`+`Async`版本|
|TryPipeIfAsync|`Pipe`的`Try`+`If`+`Async`版本|
