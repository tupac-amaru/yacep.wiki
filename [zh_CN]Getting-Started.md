# 使用之前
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

所以您如果在找一个单行字符串的解析器，且使用的平台在以上平台中，那您可以继续阅读后面的文档。除此以外如果您对这个项目的代码有兴趣，不管是想吐槽或者是想共享一部分代码，也是非常建议继续读下去的。

# 下载 [**Yacep**](https://github.com/tupac-amaru/yacep)
[**Yacep**](https://github.com/tupac-amaru/yacep) 只使用 [**NuGet**](https://www.nuget.org/packages/TupacAmaru.Yacep/) 分发包，且没有使用 [**GitHub Releases**](https://github.com/tupac-amaru/yacep/releases) 来发布包的计划。这意味着你只有两种途径来活的二进制包：
### 使用 [**NuGet**](https://www.nuget.org/packages/TupacAmaru.Yacep/) (_推荐_)
``` bash
Install-Package TupacAmaru.Yacep 
```
### 使用 [**源码**](https://github.com/tupac-amaru/yacep) 自行构建
**不建议使用这种方法，所以请自己研究。** 

要注意的是如果需要给.net4.0这类的Framework构建可用的二进制包时，您可能需要参考 [MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)。

