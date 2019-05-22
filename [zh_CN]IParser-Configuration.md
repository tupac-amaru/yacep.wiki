# IParser配置

## [ReadOnlyParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ReadOnlyParseOption.cs)
  只读配置对象 [ReadOnlyParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ReadOnlyParseOption.cs) 为  [IParser](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/IParser.cs) 提供了在分析解析字符串所需的全部配置， 配置大致分为三类。

### 第一类是禁止对一些特征字符串处理能力。
### 第二类是一系列的自定义功能，包含自定义一元及二元操作符，函数，字面值等。 
### 还有个比较特殊的专门为数值处理配置。

***

## 辅助类 [ParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ParseOption.cs) 和 [ParseOptionExtension](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Extensions/ParseOptionExtension.cs)

为了保证在 [**Yacep**](https://github.com/tupac-amaru/yacep) 分析的结果在转换为可执行代码时尽量少出现一些问题， [ReadOnlyParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ReadOnlyParseOption.cs) 对象一旦创建，其内部的属性都是只读的。

[ParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ParseOption.cs) 为辅助构建 [ReadOnlyParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ReadOnlyParseOption.cs) 而添加的一个类。而 [ParseOptionExtension](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Extensions/ParseOptionExtension.cs) 为辅助构建 [ParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ParseOption.cs) 而添加的一个类。

**通常的用法**是使用 [new](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/new-operator) 操作或 [ParseOption.CreateOption](https://github.com/tupac-amaru/yacep/blob/5a07c712cfcd5b678960458fdf305ef3ddbd9cfe/src/TupacAmaru.Yacep/ParseOption.cs#L119) 方法创建一个新的 [ParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ParseOption.cs) 对象，然后通过 [ParseOptionExtension](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Extensions/ParseOptionExtension.cs) 的扩展方法为 [ParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ParseOption.cs) 设置配置值，最后调用 [AsReadOnly](https://github.com/tupac-amaru/yacep/blob/5a07c712cfcd5b678960458fdf305ef3ddbd9cfe/src/TupacAmaru.Yacep/ParseOption.cs#L112) 方法来构建一个只读的配置  [ReadOnlyParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ReadOnlyParseOption.cs) 。

   - **示例[代码](https://github.com/tupac-amaru/yacep/tree/_resource/sample_codes/sample04)**：构建和使用 [ReadOnlyParseOption](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ReadOnlyParseOption.cs) 
```csharp
var option = new ParseOption()
    .NotAllowedArrayExpression() //不允许分析包含数组表达式的字符串
    .NotAllowedInExpression() //不允许分析包含In表达式的字符串
    .AddLiteralValue("one_hundred", 100) //添加字面值oneHundred，代表数字100
    .AddLiteralValue("two_thousand", 2000) //添加字面值twoThousand，代表数字2000
    .AddLiteralValue("two_thousand_and_one", 2100) //添加字面值twoThousand，代表数字2000
    .AddBinaryOperator("plus", (a, b) => (int)a + (int)b, 2) //添加二元操作符plus，优先级为2
    .AddBinaryOperator("is", (a, b) => (int)a == (int)b, 1) //添加二元操作符is，优先级为1，数字越小优先级越低
    .AsReadOnly();
Console.WriteLine("100 plus 2000 is 2100".Compile(option).EvaluateAs<bool>());//true
Console.WriteLine("one_hundred plus two_thousand is two_thousand_and_one".Compile(option).EvaluateAs<bool>());//true
Console.WriteLine("one_hundred plus two_thousand is 2100".Compile(option).EvaluateAs<bool>());//true
```

***

## 禁止能力
 **禁止能力是一系列当 [**Yacep**](https://github.com/tupac-amaru/yacep) 在做字符串分析解析时，不提供分析解析能力的选项。在解析不被允许的字符串时，[**Yacep**](https://github.com/tupac-amaru/yacep) 将会报错处理。**


1. ### 不允许对数组表达式进行分析解析

   不允许分析包含数组表达式的字符串，如果字符串中包含数组表达式将会抛出异常。

```csharp
"[1, 2]".ToEvaluableExpression(new ParseOption()
    .NotAllowedArrayExpression()
    .AsReadOnly());
//TupacAmaru.Yacep.Exceptions.ParseException:"Array expression is not allowed at character 0"
```


2. ### 不允许对条件表达式进行分析解析

   不允许分析包含条件表达式的字符串，如果字符串中包含条件表达式将会抛出异常。

```csharp
"true ? 1 : 2".ToEvaluableExpression(new ParseOption()
    .NotAllowedConditionExpression()
    .AsReadOnly());
//TupacAmaru.Yacep.Exceptions.ParseException:"Condition expression is not allowed at character 0"

```

3. ### 不允许对访问对象成员表达式进行分析解析

   不允许分析包含对象成员表达式的字符串，如果字符串中包含对象成员表达式将会抛出异常。

```csharp
"m.Length".ToEvaluableExpression(new ParseOption()
    .NotAllowedMemberExpression()
    .AsReadOnly());
//TupacAmaru.Yacep.Exceptions.ParseException:"Member expression is not allowed at character 1"

```

4. ### 不允许对索引表达式进行分析解析
   不允许分析包含索引表达式的字符串，如果字符串中包含索引表达式将会抛出异常。

```csharp
"m[0]".ToEvaluableExpression(new ParseOption()
    .NotAllowedIndexerExpression()
    .AsReadOnly());
//TupacAmaru.Yacep.Exceptions.ParseException:"Indexer expression is not allowed at character 1"
```

```csharp
"m['Length']".ToEvaluableExpression(new ParseOption()
    .NotAllowedIndexerExpression()
    .AsReadOnly());
//TupacAmaru.Yacep.Exceptions.ParseException:"Indexer expression is not allowed at character 1"
```

5. ### 不允许对In表达式进行分析解析
 不允许分析包含In表达式的字符串，如果字符串中包含In表达式将会抛出异常。
```csharp
"1 in (1, 2, 3)".ToEvaluableExpression(new ParseOption()
    .NotAllowedInExpression()
    .AsReadOnly());
//TupacAmaru.Yacep.Exceptions.ParseException:"In expression is not allowed at character 5"
```
 