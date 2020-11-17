CkTools最具特色的库之一，目的是将FP(函数式编程)的一些理念以非常方便的形式嵌入到传统OOP代码中,旨在让业务代码阅读通畅、逻辑顺达。

C#社区中有[CSharpFunctionalExtensions](https://github.com/vkhorikov/CSharpFunctionalExtensions)、[language-ext](https://github.com/louthy/language-ext)这样非常优秀的FP库。但我在查看这些库后发现他们都是非常FP化的扩展库，对大多数非FP的开发者来说，里面繁杂的理念、繁多的FP对象存在上手困难的情况。鉴于此，我自己移植了FP中最有帮助的`管道`和`柯里化`，让传统OOP开发者也能借助FP让业务代码顺畅。


## 使用FP之前要说
FP和OOP最大的不同是将逻辑本身当成一种需要设计的部分，在使用FP时需要有一个略微的思维转变。

OOP： 管理的目标是数据，关心的是对象与对象之间的数据流动以及产生的变化
FP:	  管理的对象是业务逻辑本身，关心的是如何组织逻辑来实现目标，也就是“函数是一等公民”

所以用FP的话，面对的是`函数`而不是`数据`







