## 方法执行器
show you code :
```csharp
this.actionExecuter
    .PipeTry(this.读取数据文件)
    .MayEndPipe(
        this.读取初始化标志,//返回bool值 成功返回true
        () => LogHelper.Info("已初始过数据，任务提前结束"))
    .PipeTry(this.初始化数据)
    .PipeTry(this.写入初始化标志)
```

目的就是不同的函数组织在一起，统一配置调用方式、顺序、什么时候结束


## 使用方式
```csharp
//初始化
ActionExecuter<int> actionExecuter = ActionExecuter<int>.Init();
//ActionExecuter actionExecuter = ActionExecuter.Init();//无返回值时
//ActionExecuter<int> actionExecuter = ActionExecuter.Init((int t)=>100);//通过一个默认值函数初始化

//配置管道
actionExecuter
    .Pipe(函数)
    .PipeTry(函数)
    .MayEndPipe(bool值,后续函数)//为true时执行后续函数
    .PipeTry(函数,异常处理函数)

//执行
int result = actionExecuter.ExecuteAndResult();//执行并返回结果
actionExecuter.Execute();//执行 不返回结果
int result=actionExecuter.Result;//取出结果

```

推荐使用一整个`Class`来写，这样可以对外屏蔽细节，如:
```csharp
    public class IdGenerator
    {
        private readonly ActionExecuter<string> executer;
        private string companyId = string.Empty;
        private string name = string.Empty;
        private string age = string.Empty;

        //假定传递进来的查询参数，dbCtx为数据库上下文对象，companyName为公司名称
        public IdGenerator(string companyName, object dbCtx)
        {
            this.executer = ActionExecuter<string>.Init("0000");//初始化默认返回值 也可以不传

            this.executer
                .Pipe(this.SetCompanyId)
                .Pipe(this.SetName)
                .Pipe(this.SetAge)
                .Pipe(this.BuildId);
        }

        //对外暴露的 方法
        public string GetId() => this.executer.ExecuteAndResult();

        //内部的步骤方法
        private void SetCompanyId() => this.companyId = "cd";//假定读取过数据库后获取到的公司Id为"cd"
        private void SetName() => this.name = "zs";
        private void SetAge() => this.age = "25";
        private void BuildId() => this.executer.Result = $"{this.companyId}{this.name}{this.age}";//设置结果
    }

//调用时-每次
new IdGenerator("cd",ctx).GetId();
```
executer实例不管调用几次`Execute`或`ExecuteAndResult`都只会执行一次，避免过度执行。如果确实需要再次执行，可以调用`Reset`来重置标记。



## 支持的管道类型
函数执行器的执行方式类似管道，每一段都是一个节点，后期考虑异步的版本。

|函数|作用|示例|
|----|--|--|
|Pipe|管道，最常用||
|PipeIf|有条件管道,根据情况添加节点| //添加exp2<br/> executer.PipeIf(false,exp1,exp2);|
|End|结束管道| //exp1不会执行<br/> executer.End().Pipe(exp1);|
|EndIf|有条件结束管道| //exp1不会执行，在结束后执行exp10<br/> executer.EndIf(true,exp10).Pipe(exp1);|
|Debug|调试,用于在管道中间插入调试| //exp1执行前，会先输出abc <br/> executer.Debug(()=>log("abc")).Pipe(exp1);|
|DebugIf|有条件调试| //exp1执行前，会先输出abc <br/> executer.Debug(true,()=>log("abc")).Pipe(exp1);|
|Try|异常捕捉| //exp1报错时，执行exExp <br/> executer.Try(exp1,exExp);|
|TryThrow|异常捕捉后抛出| //exp1报错时，执行exExp处理，然后抛出 <br/> executer.TryThrow(exp1,exExp);|
|Concat|连接| //将其它执行器的节点追加过来 <br/> executer.Concat(oldExecuter);|
|Reset|重启| //标记执行器状态为未执行过，结果重置，可再次执行 <br/> executer.Reset();|
|Continue|继续| //标记执行器状态为未结束，后续节点可继续执行 <br/> executer.Continue(); |

## 原理
`ActionExecuter`内部有2个属性`IsEnd`和`Result`（泛型版本才有），执行流程:

1. 初始化:调用`Init`方法初始化一个执行器，传递默认值、决定返回值类型
2. 构建管道: 使用各种管道扩展方法添加管道节点
3. 执行: 执行器遍历`管道数组`，每次执行后判断`IsEnd`属性，如果为False代表执行结束，后续节点不会再执行

当管道函数不够用时，你也可以可以给`ActionExecuter`编写扩展方法，控制这2个属性即可。