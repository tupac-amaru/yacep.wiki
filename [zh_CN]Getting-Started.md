## 使用之前
在开始使用之前，您需要对 [**Yacep**](https://github.com/tupac-amaru/yacep) 有简单的认识，**它是一个表达式解析器，且只能解析单行字符串**。

如果您需要一个支持多行且包含上下文的解析器，推荐您在 [**IronLanguages**](https://github.com/IronLanguages) 中找一个喜欢的语言类型。

[**Yacep**](https://github.com/tupac-amaru/yacep) 基于 [**netstandard2.0**](https://github.com/dotnet/standard/blob/master/docs/versions/netstandard2.0.md) 构建，所以它支持的平台情况如下：
* .NET Core 2.0 
* .NET Framework 4.6.1
* Mono 5.4
* Xamarin.iOS 10.14
* Xamarin.Mac 3.8
* Xamarin.Android 8.0
* Universal Windows Platform 10.0.16299

所以您如果在找一个单行字符串的解析器，且使用的平台在以上平台中，那您可以继续阅读后面的文档。除此以外如果您对这个项目的代码有兴趣，不管是想吐槽或者是想贡献一部分代码，也是非常建议继续读下去的。

***

## 下载 [**Yacep**](https://github.com/tupac-amaru/yacep)
[**Yacep**](https://github.com/tupac-amaru/yacep) 只使用 [**NuGet**](https://www.nuget.org/packages/TupacAmaru.Yacep/) 分发包，且没有使用 [**GitHub Releases**](https://github.com/tupac-amaru/yacep/releases) 来发布包的计划。这意味着你只有两种途径来活的二进制包：
### 使用 [**NuGet**](https://www.nuget.org/packages/TupacAmaru.Yacep/) (_推荐_)
``` bash
Install-Package TupacAmaru.Yacep 
```
### 使用 [**源码**](https://github.com/tupac-amaru/yacep) 自行构建
**不建议使用这种方法，所以请自己研究。** 

要注意的是如果需要给.net4.0这类的Framework构建可用的二进制包时，您可能需要参考 [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)。

***

## 核心功能

[**Yacep**](https://github.com/tupac-amaru/yacep) 作为一个表达式解析器，必须具备能够将一段有效的字符串并转换成一棵抽象语法树的能力. 除此以外还实现了一个简单的编译器，支持将抽象语法树转换成一段可以执行的代码的能力。 解析器与编译的关系如下图：

![Flow](https://raw.githubusercontent.com/tupac-amaru/yacep/_resource/parser_flow.png)

所以 [**Yacep**](https://github.com/tupac-amaru/yacep) 的有两个核心接口：

|对象名称|接口名称|功能简介|内部实现|
|-|-|-|-|
|分析解释器|[IParser](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/IParser.cs)| 基于 [词法分析](https://en.wikipedia.org/wiki/Lexical_analysis) 将字符串转换为 [抽象语法树](https://en.wikipedia.org/wiki/Abstract_syntax_tree) | [Parser.cs](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Parser.cs)|
|编译器|[ICompiler](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/ICompiler.cs)| 利用 [Emit](https://docs.microsoft.com/zh-cn/dotnet/api/system.reflection.emit?view=netcore-2.2) 将 [抽象语法树](https://en.wikipedia.org/wiki/Abstract_syntax_tree) 转换为 [IL](https://en.wikipedia.org/wiki/Common_Intermediate_Language)|[Compiler.cs](https://github.com/tupac-amaru/yacep/blob/master/src/TupacAmaru.Yacep/Core/Compiler.Common.cs)|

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