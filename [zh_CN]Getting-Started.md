## 使用之前
在开始使用之前，您需要对 [**Yacep**](https://github.com/tupac-amaru/yacep) 有简单的认识，**它是一个表达式解析器，且只能解析单行字符串**。

如果您需要一个支持多行且包含上下文的解析器，推荐您在 [**IronLanguages**](https://github.com/IronLanguages) 中找一个喜欢的语言类型。

[**Yacep**](https://github.com/tupac-amaru/yacep)[可读为:耶思普] 基于 [**netstandard2.0**](https://github.com/dotnet/standard/blob/master/docs/versions/netstandard2.0.md) 构建，所以它支持的平台情况如下：
* .NET Core 2.0 
* .NET Framework 4.6.1
* Mono 5.4
* Xamarin.iOS 10.14
* Xamarin.Mac 3.8
* Xamarin.Android 8.0
* Universal Windows Platform 10.0.16299

所以您如果在找一个单行字符串的解析器，且使用的平台在以上平台中，请您可以继续阅读后面的文档。除此以外如果您对这个项目的代码有兴趣，不管是想吐槽或者是想贡献一部分代码，也非常建议读一下此文档。

***

## 核心功能
### 核心对象
[**Yacep**](https://github.com/tupac-amaru/yacep) 作为一个表达式解析器，具备能够将一段有效的字符串并转换成一棵抽象语法树的能力. 除此以外还实现了一个简单的编译器，支持将抽象语法树转换成一段可以执行的代码的能力。 解析器与编译器的关系如下图：

![Flow](https://raw.githubusercontent.com/tupac-amaru/yacep/_resource/parser_flow.png)

所以 [**Yacep**](https://github.com/tupac-amaru/yacep) 的有两个核心接口：

|对象名称|接口名称|功能简介|内部实现|
|-|-|-|-|
|分析解释器|[IParser](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/IParser.cs)| 基于 [词法分析](https://en.wikipedia.org/wiki/Lexical_analysis) 将字符串转换为 [抽象语法树](https://en.wikipedia.org/wiki/Abstract_syntax_tree) | [Parser.cs](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Parser.cs)|
|编译器|[ICompiler](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ICompiler.cs)| 利用 [Emit](https://docs.microsoft.com/zh-cn/dotnet/api/system.reflection.emit?view=netcore-2.2) 将 [抽象语法树](https://en.wikipedia.org/wiki/Abstract_syntax_tree) 转换为 [IL](https://en.wikipedia.org/wiki/Common_Intermediate_Language)|[Compiler.cs](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Compiler.Common.cs)|


[**Yacep**](https://github.com/tupac-amaru/yacep) 当前实现的 [Parser](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Parser.cs) 可以支持5种Token，7种表达式。

### 5种Token

|Token|释义|样例|说明|
|-|-|-|-|
|[Number](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/ConstantExpression.cs)|数值|`12`, `-90`, `8.9`| 数值有特殊处理以防止出现精度问题，见下表|
|[String](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/ConstantExpression.cs)|字符串|`'hello'`, `"world"`|同时支持单引号及双引号|
|[Literal](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/LiteralExpression.cs)|字面量|`true`, `false`|支持自定义字面量，比如也可以将T映射为true|
|[Identifier](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/IdentifierExpression.cs)|标识符|`a`, `b`|标识符会在最终代码执行时绑定到具体对象|
|[NakedFunction](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/NakedFunctionCallExpression.cs)|函数|`len([1, 2])`, `sum([12, 34])`|支持自定义函数|


**重要!!!** [**Yacep**](https://github.com/tupac-amaru/yacep) 中是没有带符号数字的,因为符号 `-` 可以被重定义为其他意义. 但是为了方便广大C#开发者的使用习惯,内部会按照值的大小在读取的时候动态转换类型. 如果一个整数大于 [4294967295](https://docs.microsoft.com/en-us/dotnet/api/system.uint32.maxvalue?view=netstandard-2.0) 会被读取为 `ulong` 类型,如果还大于 [2147483648](https://docs.microsoft.com/en-us/dotnet/api/system.int32.maxvalue?view=netstandard-2.0) 就会被读取为 `integer` 类型,否则就会读取为 `int` 类型. 

**这个特性可 [配置](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration) 的。**

 
|数值类型|C#值类型| 描述 
|-|-|-|
|ulong |[UInt64](https://docs.microsoft.com/en-us/dotnet/api/system.uint64?view=netstandard-2.0)|如果一个整数大于 [4294967295](https://docs.microsoft.com/en-us/dotnet/api/system.uint32.maxvalue?view=netstandard-2.0) 会被读取为 `ulong` 类型.|
|integer |[UInt32](https://docs.microsoft.com/en-us/dotnet/api/system.uint32?view=netstandard-2.0)|如果还大于 [2147483648](https://docs.microsoft.com/en-us/dotnet/api/system.int32.maxvalue?view=netstandard-2.0) 就会被读取为 `integer`|
|int |[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=netstandard-2.0)|小于 [2147483648](https://docs.microsoft.com/en-us/dotnet/api/system.int32.maxvalue?view=netstandard-2.0) 的数值|
|decimal |[Decimal](https://docs.microsoft.com/en-us/dotnet/api/system.decimal?view=netstandard-2.0)| 十进制浮点数


### 7种表达式

|表达式|释义|样例|说明|
|-|-|-|-|
|[Unary](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/UnaryExpression.cs)|一元操作|`!true`|支持自定义一元操作符|
|[Binary](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/BinaryExpression.cs)|二元操作|`1+2`|支持自定义二元操作符，且支持优先级(数字越小优先级越低)|
|[Array](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/ArrayExpression.cs)|数组表达式|`[1, 2, 3]`|不区分元素类型，数组在内存中都是Object类型|
|[Conditional](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/ConditionalExpression.cs)|条件表达式|`true ? 1 : 2`|如果条件值不为bool类型，会按照后面所述的规则转换|
|[Member](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/ObjectMemberExpression.cs)|成员表达式|`m.Length`|支持访问对象的成员，属性，字段，方法等|
|[Indexer](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/ObjectMemberExpression.cs)|索引表达式|`m[0]`, `m['Length']`|如果是对数组或者字典对象使用索引将直接调用其索引器，否则等同于获取对象成员|
|[In](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Expressions/InExpression.cs)|In表达式|`1 in (1, 2, 3)`|检测一个值是否在一个数组中|

**上述表达式是否生效是可 [配置](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration) 的。**

**重要!!!** [**Yacep**](https://github.com/tupac-amaru/yacep) 中，小于等于0的数，空字符串以及为null的对象在转换为bool值的时候等于false。大于0的数，不为空的字符串，不为null的对象，在转换为bool值的时候等于true

***


## 下载 [**Yacep**](https://github.com/tupac-amaru/yacep)
[**Yacep**](https://github.com/tupac-amaru/yacep) 只使用 [**NuGet**](https://www.nuget.org/packages/TupacAmaru.Yacep/) 分发包，且没有使用 [**GitHub Releases**](https://github.com/tupac-amaru/yacep/releases) 来发布包的计划。这意味着你只有两种途径来获取二进制包：
### 使用 [**NuGet**](https://www.nuget.org/packages/TupacAmaru.Yacep/) (_推荐_)
``` bash
Install-Package TupacAmaru.Yacep 
```
### 使用 [**源码**](https://github.com/tupac-amaru/yacep) 自行构建
**不建议使用这种方法，所以请自己研究。** 

要注意的是如果需要给.net4.0这类的Framework构建可用的二进制包时，您可能需要参考 [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)。

***

## 使用Parser分析字符串获取对应的抽象语法树 [代码](https://github.com/tupac-amaru/yacep/tree/_resource/sample_codes/sample01) 



1. ### 注册Parser实例
   **_推荐使用接口，因为它意味着更低的耦合。如果不能使用接口，推荐使用默认实例，尽量不要手动创建Parser默认实现的实例_**


   - **示例代码**：添加[IParser](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Parser.cs)接口的默认实现到IServiceCollection中, **推荐注册为单例**

```csharp
services.AddSingleton<TupacAmaru.Yacep.IParser, TupacAmaru.Yacep.Core.Parser>();
// or services.AddSingleton(TupacAmaru.Yacep.Core.Parser.Default);
```
 
2. ### 获取抽象语法树
   - **示例代码**：使用默认配置获取抽象语法树

```csharp
var container = context.RequestServices;
var parser = container.GetService<TupacAmaru.Yacep.IParser>();// 获取Parser实例 
var expression = parser.Parse(字符串表达式);
```

3. ### 控制台输出抽象语法树
   [**Yacep**](https://github.com/tupac-amaru/yacep) 中实现了一个很简单的抽象语法树格式化工具，它的接口是 [IFormatter](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/IFormatter.cs)，默认实现 [Formatter](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Formatter.cs)


    - **示例代码**：控制台输出抽象语法树

```csharp
var container = context.RequestServices;
var parser = container.GetService<TupacAmaru.Yacep.IParser>();// 获取Parser实例 
var formatter = container.GetService<TupacAmaru.Yacep.IFormatter>();// 获取Parser实例
var expression = parser.Parse("x+y+m*12");
Console.Write(formatter.Format(expression))
```

***

## 使用Compiler转换抽象语法树为可执行代码 [代码](https://github.com/tupac-amaru/yacep/tree/_resource/sample_codes/sample02)
1. ### 注册Compiler实例
   **_推荐使用接口，因为它意味着更低的耦合。如果不能使用接口，推荐使用默认实例，尽量不要手动创建Compiler默认实现的实例_**


   - **示例代码**：添加[ICompiler](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Compiler.Common.cs)接口的默认实现到IServiceCollection中, **推荐注册为单例**

```csharp
services.AddSingleton<TupacAmaru.Yacep.IParser, TupacAmaru.Yacep.Core.Compiler>();
// or services.AddSingleton(TupacAmaru.Yacep.Core.Compiler.Default);
```
 
2. ### 获取抽象语法树
   - **示例代码**：使用默认配置获取抽象语法树

```csharp
var container = context.RequestServices;
var parser = container.GetService<TupacAmaru.Yacep.IParser>();// 获取Parser实例 
var expression = parser.Parse(字符串表达式);
```

3. ### 转换抽象语法树为可执行对象 
    - **示例代码**：转换抽象语法树为可执行对象 

```csharp
var container = context.RequestServices;
var parser = container.GetService<TupacAmaru.Yacep.IParser>();// 获取Parser实例 
var compiler = container.GetService<TupacAmaru.Yacep.ICompiler>();// 获取Compiler实例
var expression = parser.Parse("x+y+m*12");
var evaluator = compiler.Compile(expression);
```

4. ### 调用可执行对象方法
    - **示例代码**：转换抽象语法树为可执行对象 

```csharp
var container = services.BuildServiceProvider();
var parser = container.GetService<IParser>(); // 获取Parser实例 
var compiler = container.GetService<ICompiler>(); // 获取Compiler实例
var expression = parser.Parse("x-y+m*12");
var evaluator = compiler.Compile(expression);
Console.Write(evaluator.Evaluate(new { x = 110, y = 10, m = 2 }));
```