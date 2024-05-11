## FP函数
函数编程中的核心，这部分介绍Fp味道的C#方法，主要是基础功能函数和操作函数（操作符）。基础功能函数包含常用的`Log`,`IsNull`之类的函数，操作函数包含`Compose`，`Currying`等把函数组合为新函数的函数。

PS： 所有FP函数如果有多个参数时，均返回`高阶函数`

## 右结合
函数式编程均为`右结合`，使用方式和传统的不太一样：
- 传统：调用时最常用的参数放在最左边，如: `func(a, b, c)`，调用时参数的顺序是`a, b, c`。
- FP: 调用时最常用的参数放在最右边，如: `func(a, b, c)`，调用时参数的顺序是`c, b, a`。


## 使用方式
有两种：
```csharp
//命名空间处
using static CkTools.FP.CkFunctions;
Compose(exp2,exp1);
//or
using  CkTools.FP;
CkFunctions.Compose(exp2,exp1);
```

通常情况下`CkFunctions`下面的函数均为`函数操作符`，返回值是`委托`。`函数操作符`是帮助我们构建新的函数


## 操作符
每一种操作符有多种重载以适应不同的情况，具体可以在使用时按`F12`查看`CkTools.FP.CkFunctions`类，所有方法均挂载这个下面。

FP相关的函数太多，这里列举不完，按类型介绍一波：
|类型|说明|示例|
|-------------|------|--------|
|CheckNull|判断是否为Null或Empty| //一次判空5个参数<br/> CheckNullWithException(notNull, nullArg1, nullArg2, nullArg3, nullArg4, nullArg5)|
|Common|一些小的公共功能| //循环处理<br/> ForeachEnd<ArgInfo>(joinMsgThrow)(isArgNullOrEmpty)(args) |
|Compose|组合，将多个函数组合为1个函数| //3个函数聚合为1个<br/>  Func<..> func = Compose(Test1,Test11,Test1)|
|Currying|柯里化，将一个函数转换为高阶函数| //将log转换为高阶函数<br/> Func<..> func = Currying(log)|
|Partial|分部，将高阶函数转换为普通函数| Action<int,Action< int>> ha = t=>d=>t+d;<br/> Action<int,int> action = Partial()|
|FpConst|一些常量类的函数| Log(FpConst.NowDayStr)(msg);<br/> Func<char> a = FpConst.Char('a')|
|If|就是If| Action newAction = CkFunctions.If(trueAction,falseAction,FpConst.False)|
|Try|就是try| //发生异常后处理<br/> Action tryAction = CkFunctions.Try(exAction, action)|
|TryThrow|就是try后再throw| //发生异常后处理，再抛出<br/> Action tryAction = CkFunctions.TryThrow(exAction, action)|
|Log|Log相关| Action<Func<string>> baseLog = CkFunctions.Log(Console.WriteLine)(CkFunctions.DefaultLogFormat)<br/> baseLog(()=>"log");//调用Log函数|
|File|常用的处理文件的函数| //判断文件中否为全名<br/> IsFullFileName(fileName)|