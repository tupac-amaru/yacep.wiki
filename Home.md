# 中文
## 新手入门
* [使用之前](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D)
* [核心功能](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E6%A0%B8%E5%BF%83%E5%8A%9F%E8%83%BD)
    * [核心对象](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E6%A0%B8%E5%BF%83%E5%AF%B9%E8%B1%A1)
    * [5种Token](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#5%E7%A7%8Dtoken)
    * [7种表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#7%E7%A7%8D%E8%A1%A8%E8%BE%BE%E5%BC%8F)
* [下载 Yacep](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%B8%8B%E8%BD%BD-yacep)
* [使用Parser分析字符串获取对应的抽象语法树](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%BD%BF%E7%94%A8parser%E5%88%86%E6%9E%90%E5%AD%97%E7%AC%A6%E4%B8%B2%E8%8E%B7%E5%8F%96%E5%AF%B9%E5%BA%94%E7%9A%84%E6%8A%BD%E8%B1%A1%E8%AF%AD%E6%B3%95%E6%A0%91-%E4%BB%A3%E7%A0%81)
* [使用Compiler转换抽象语法树为可执行代码](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%BD%BF%E7%94%A8compiler%E8%BD%AC%E6%8D%A2%E6%8A%BD%E8%B1%A1%E8%AF%AD%E6%B3%95%E6%A0%91%E4%B8%BA%E5%8F%AF%E6%89%A7%E8%A1%8C%E4%BB%A3%E7%A0%81-%E4%BB%A3%E7%A0%81)

## 在线试玩解析器

**地址**: http://yacep.datasark.com/index.html

**注**: 网站([源码](https://github.com/tupac-amaru/yacep/tree/_resource/tools/ASTViewer))运行在[VirMach](https://virmach.com/)的服务器上(型号:SSD256),具体配置如下:

![VirMach](https://raw.githubusercontent.com/tupac-amaru/yacep/_resource/virmach.png)

因为这个服务器主要是用来做一些 _连通世界事情_ , 为保障操作系统(CentOS 7 x86_64 Minimal v2)和一些必要的软件的运行, 这个机器常年空闲的内存不到20M, 所以如果出现网站不能访问的情况, 请多刷新几次试试 :)
## 词法分析配置

* [配置对象](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#readonlyparseoption)
    * [为什么配置是只读的](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%BA%E4%BB%80%E4%B9%88%E9%85%8D%E7%BD%AE%E6%98%AF%E5%8F%AA%E8%AF%BB%E7%9A%84)
    * [可以配置哪些功能](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E5%8F%AF%E4%BB%A5%E9%85%8D%E7%BD%AE%E5%93%AA%E4%BA%9B%E5%8A%9F%E8%83%BD)
* [辅助配置类](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%BE%85%E5%8A%A9%E7%B1%BB-parseoption-%E5%92%8C-parseoptionextension)
* [禁止能力](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E7%A6%81%E6%AD%A2%E8%83%BD%E5%8A%9B) 
    * [不允许对数组表达式进行分析解析](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E6%95%B0%E7%BB%84%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [不允许对条件表达式进行分析解析](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E6%9D%A1%E4%BB%B6%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [不允许对访问对象成员表达式进行分析解析](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E8%AE%BF%E9%97%AE%E5%AF%B9%E8%B1%A1%E6%88%90%E5%91%98%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [不允许对索引表达式进行分析解析](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E7%B4%A2%E5%BC%95%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [不允许对In表达式进行分析解析](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9in%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90) 
* [禁用数值转换](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E7%A6%81%E7%94%A8%E6%95%B0%E5%80%BC%E8%BD%AC%E6%8D%A2-%E4%B8%8D%E6%8E%A8%E8%8D%90%E7%A6%81%E7%94%A8%E6%AD%A4%E7%89%B9%E6%80%A7)
* [自定义字面值](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E5%AD%97%E9%9D%A2%E5%80%BC)
    * [内置的字面值](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E5%86%85%E7%BD%AE%E7%9A%84%E5%AD%97%E9%9D%A2%E5%80%BC)
    * [清除内置的字面量](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E6%B8%85%E9%99%A4%E5%86%85%E7%BD%AE%E7%9A%84%E5%AD%97%E9%9D%A2%E9%87%8F)
    * [自定义字面量](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E5%AD%97%E9%9D%A2%E9%87%8F-%E4%BB%A3%E7%A0%81)
* [自定义一元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%80%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)
    * [内置的一元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E5%86%85%E7%BD%AE%E7%9A%84%E4%B8%80%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)
    * [清除内置的一元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E6%B8%85%E9%99%A4%E5%86%85%E7%BD%AE%E7%9A%84%E4%B8%80%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)
    * [自定义一元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%80%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6-%E4%BB%A3%E7%A0%81)
* [自定义二元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BA%8C%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)
    * [内置的二元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E5%86%85%E7%BD%AE%E7%9A%84%E4%BA%8C%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)
    * [清除内置的二元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E6%B8%85%E9%99%A4%E5%86%85%E7%BD%AE%E7%9A%84%E4%BA%8C%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)
    * [自定义二元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BA%8C%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6-%E4%BB%A3%E7%A0%81)
* [自定义函数](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E5%87%BD%E6%95%B0)
    * [内置的函数](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E5%86%85%E7%BD%AE%E7%9A%84%E5%87%BD%E6%95%B0)
       * [5个统计类函数](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#5%E4%B8%AA%E7%BB%9F%E8%AE%A1%E7%B1%BB%E5%87%BD%E6%95%B0-%E5%AE%9E%E7%8E%B0%E4%BB%A3%E7%A0%81)
       * [9个日期类函数](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#9%E4%B8%AA%E6%97%A5%E6%9C%9F%E7%B1%BB%E5%87%BD%E6%95%B0-%E5%AE%9E%E7%8E%B0%E4%BB%A3%E7%A0%81)
    * [清除内置的函数](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E6%B8%85%E9%99%A4%E5%86%85%E7%BD%AE%E7%9A%84%E5%87%BD%E6%95%B0)
    * [自定义函数](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E5%87%BD%E6%95%B0-%E4%BB%A3%E7%A0%81)

## 编译配置
* [运行时绑定](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#%E8%BF%90%E8%A1%8C%E6%97%B6%E7%BB%91%E5%AE%9A)
* [修改运行时绑定](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#%E4%BF%AE%E6%94%B9%E8%BF%90%E8%A1%8C%E6%97%B6%E7%BB%91%E5%AE%9A)
   * [条件表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#%E6%9D%A1%E4%BB%B6%E8%A1%A8%E8%BE%BE%E5%BC%8F)
   * [In表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#in%E8%A1%A8%E8%BE%BE%E5%BC%8F)
   * [成员表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#%E6%88%90%E5%91%98%E8%A1%A8%E8%BE%BE%E5%BC%8F)
   * [索引表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#%E7%B4%A2%E5%BC%95%E8%A1%A8%E8%BE%BE%E5%BC%8F)
   * [函数调用表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DCompiler-Configuration#%E5%87%BD%E6%95%B0%E8%B0%83%E7%94%A8%E8%A1%A8%E8%BE%BE%E5%BC%8F)


# English
_TBD_