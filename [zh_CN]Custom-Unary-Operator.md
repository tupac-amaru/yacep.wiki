# 自定义一元操作符

## 内置的一元操作符
  [**Yacep**](https://github.com/tupac-amaru/yacep) 内置了三个一元操作符( [实现代码](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/BuiltIn/UnaryOperators.cs) )

|符号|释义|操作|
|-|-|-|
|+|正号|表示数学中的正号 [+](https://en.wikipedia.org/wiki/Plus_and_minus_signs#Plus_sign)|
|-|负号|表示数学中的负号 [-](https://en.wikipedia.org/wiki/Plus_and_minus_signs#Minus_sign)|
|!|非|表示一个非操作，返回一个bool值 |

_**注意**_：[**Yacep**](https://github.com/tupac-amaru/yacep) 中，小于等于0的数，空字符串以及为null的对象在转换为bool值的时候等于false。大于0的数，不为空的字符串，不为null的对象，在转换为bool值的时候等于true

 
 - **示例代码**：使用默认配置获取抽象语法树 [代码](https://github.com/tupac-amaru/yacep/tree/_resource/sample_codes/sample03)

``` csharp
//代码使用了Yacep内的扩展方法，Yacep所有的扩展方法都在命名空间TupacAmaru.Yacep.Extensions下
Console.WriteLine("+m".Compile().Evaluate(new { m = 12 }));//12
Console.WriteLine("-m".Compile().Evaluate(new { m = 12 }));//-12
Console.WriteLine("!m".Compile().Evaluate(new { m = 12 }));//False
```

## 清除内置的一元操作符
  [**Yacep**](https://github.com/tupac-amaru/yacep) 支持将内置的三个一元操作符清除掉

