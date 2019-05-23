# 编译配置

## 修改运行时绑定
 [**Yacep**](https://github.com/tupac-amaru/yacep) 中默认实现的编译器支持对下表中的5种表达式修改运行时绑定. [**Yacep**](https://github.com/tupac-amaru/yacep) 中一元操作符和二元操作符可以在[词法分析配置](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration)中修改运行指令.
 
对表达式做运行时绑定相关的类在命名空间 [TupacAmaru.Yacep.Evaluators](https://github.com/tupac-amaru/yacep/tree/master/src/TupacAmaru.Yacep/Evaluators) 下, 为了能使您编写的运行时绑定函数能够生效, 请在创建 [Compiler](https://github.com/tupac-amaru/yacep/blob/0d627dd934bcfc4ae7cbc3a03dc84493acc04564/src/TupacAmaru.Yacep/Core/Compiler.Common.cs#L33) 时传入对应的参数.


|表达式|绑定类|说明|
|-|-|-|
|条件表达式|[ConditionExpressionEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ConditionEvaluator.cs)|修改条件表达式的运行结果|
|In表达式|[InEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/InEvaluator.cs)|修改In表达式的运行结果|
|成员表达式|[ObjectMemberEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs)|形如 `a.b.c`|
|索引表达式|[ObjectMemberEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/ObjectMemberEvaluator.cs)|形如 `a[0]` 或 `a['name']`|
|函数调用表达式|[SimpleFunctionEvaluator](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Evaluators/SimpleFunctionEvaluator.cs)|形如 `a()` 或 `a.b.c()`|
 


