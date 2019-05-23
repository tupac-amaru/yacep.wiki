# 编译配置

## 运行时绑定
 为了提高性能([查看基准测试报告](https://github.com/tupac-amaru/yacep/tree/_benchmark)), [**Yacep**](https://github.com/tupac-amaru/yacep) 在遍历抽象语法树时, 会按照抽象语法树的树节点分析对应的节点类型用 [Emit](https://docs.microsoft.com/zh-cn/dotnet/api/system.reflection.emit?view=netcore-2.2) 转换为 [IL](https://en.wikipedia.org/wiki/Common_Intermediate_Language),在生成 [IL](https://en.wikipedia.org/wiki/Common_Intermediate_Language) 的时候会根据编译器的配置对表达式对运行时绑定.

 [**Yacep**](https://github.com/tupac-amaru/yacep) 中默认实现的编译器支持对下表中的5种表达式修改运行时绑定. [**Yacep**](https://github.com/tupac-amaru/yacep) 中一元操作符和二元操作符可以在[词法分析配置](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration)中修改运行指令.
 
对表达式做运行时绑定相关的类在命名空间 [TupacAmaru.Yacep.Evaluators](https://github.com/tupac-amaru/yacep/tree/master/src/TupacAmaru.Yacep/Evaluators) 下, 为了能使您编写的运行时绑定函数能够生效, 请在创建 [Compiler](https://github.com/tupac-amaru/yacep/blob/0d627dd934bcfc4ae7cbc3a03dc84493acc04564/src/TupacAmaru.Yacep/Core/Compiler.Common.cs#L33) 时传入对应的参数.


|表达式|绑定类|说明|
|-|-|-|
|条件表达式|[ConditionExpressionEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ConditionEvaluator.cs)|修改条件表达式的运行结果|
|In表达式|[InEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/InEvaluator.cs)|修改In表达式的运行结果|
|成员表达式|[ObjectMemberEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs)|形如 `a.b.c`|
|索引表达式|[ObjectMemberEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs)|形如 `a[0]` 或 `a['name']`|
|函数调用表达式|[SimpleFunctionEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/SimpleFunctionEvaluator.cs)|形如 `a()` 或 `a.b.c()`|
 
## 修改运行时绑定

### 条件表达式
  可以创建委托[ConditionExpressionEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ConditionEvaluator.cs)的新实例,来修改条件表达式的运行时绑定
#### 默认实现
 [**Yacep**](https://github.com/tupac-amaru/yacep) 的默认实现参考了C#中的[?:](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator)的实现, 且对于条件表达式的条件值按照以下规则转换为bool类型.
 
 小于等于0的数，空字符串以及为null的对象在转换为bool值的时候等于`false`。大于0的数，不为空的字符串，不为null的对象，在转换为bool值的时候等于`true`。

### In表达式
  可以创建委托[InEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/InEvaluator.cs)的新实例,来修改In表达式的运行时绑定
#### 默认实现
 [**Yacep**](https://github.com/tupac-amaru/yacep) 的默认实现使用了[Enumerable.Contains]https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable.contains?view=netcore-2.2#System_Linq_Enumerable_Contains__1_System_Collections_Generic_IEnumerable___0____0_)来判定一个对象是否在集合中.


### 成员表达式
  可以创建委托[ObjectMemberEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs)的新实例,来修改成员表达式的运行时绑定
#### 默认实现
 [**Yacep**](https://github.com/tupac-amaru/yacep) 的 [默认实现](https://github.com/tupac-amaru/yacep/blob/0d627dd934bcfc4ae7cbc3a03dc84493acc04564/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs#L7) 会按照属性, 字段, 最后是函数的方式来查找成员. 查找失败时, 会将对象视作[dynamic](https://docs.microsoft.com/en-us/dotnet/api/system.dynamic.dynamicmetaobject?view=netcore-2.2)查找一次. 再次查找失败时, 会将对象视作[IDictionary<TKey,TValue>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2?view=netcore-2.2)做一次键值查找.再次查找失败时, 会尝试查看对象是否有可用的[索引器](https://docs.microsoft.com/en-us/dotnet/csharp/indexers)做最后一次查找, 如果以上查找过程都未能找到名称对应的成员则报错. 

### 索引表达式
  可以创建委托[ObjectMemberEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs)的新实例,来修改索引表达式的运行时绑定
#### 默认实现
 [**Yacep**](https://github.com/tupac-amaru/yacep) 的 [默认实现](https://github.com/tupac-amaru/yacep/blob/0d627dd934bcfc4ae7cbc3a03dc84493acc04564/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs#L7) 会优先查找对象的索引器, 如果查找失败则会按照属性, 字段, 最后是函数的方式来查找对象成员. 查找失败时, 会将对象视作[dynamic](https://docs.microsoft.com/en-us/dotnet/api/system.dynamic.dynamicmetaobject?view=netcore-2.2)查找一次. 再次查找失败时, 会将对象视作[IDictionary<TKey,TValue>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2?view=netcore-2.2)做一次键值查找.再次查找失败时, 会尝试查看对象是否有可用的[索引器](https://docs.microsoft.com/en-us/dotnet/csharp/indexers)做最后一次查找, 如果以上查找过程都未能找到名称对应的成员则报错. 

 ### 函数调用表达式
  可以创建委托[SimpleFunctionEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/SimpleFunctionEvaluator.cs)的新实例,来修改函数调用表达式的运行时绑定
#### 默认实现
 [**Yacep**](https://github.com/tupac-amaru/yacep) 的[默认实现](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/SimpleFunctionEvaluator.cs)会将对象视作无参函数做一次转换.如果转换失败,则尝试转换只有一个参数的函数, 如果再次转换失败,则尝试转换有多个参数的函数. 转换成功则按照参数做相应的调用,如果不能转换为上述三种则函数调用失败. 




 

