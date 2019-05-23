# 中文
## 新手入门
* [使用之前](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D)
* [核心功能](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E6%A0%B8%E5%BF%83%E5%8A%9F%E8%83%BD)
    * [核心对象](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E6%A0%B8%E5%BF%83%E5%AF%B9%E8%B1%A1)
    * [5种Token](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#5%E7%A7%8Dtoken)
    * [7种表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#7%E7%A7%8D%E8%A1%A8%E8%BE%BE%E5%BC%8F)
* [下载 Yacep](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%B8%8B%E8%BD%BD-yacep)
* [使用Parser](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%BD%BF%E7%94%A8parser%E5%88%86%E6%9E%90%E5%AD%97%E7%AC%A6%E4%B8%B2%E8%8E%B7%E5%8F%96%E5%AF%B9%E5%BA%94%E7%9A%84%E6%8A%BD%E8%B1%A1%E8%AF%AD%E6%B3%95%E6%A0%91-%E4%BB%A3%E7%A0%81)
* [使用Compiler](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DGetting-Started#%E4%BD%BF%E7%94%A8compiler%E8%BD%AC%E6%8D%A2%E6%8A%BD%E8%B1%A1%E8%AF%AD%E6%B3%95%E6%A0%91%E4%B8%BA%E5%8F%AF%E6%89%A7%E8%A1%8C%E4%BB%A3%E7%A0%81-%E4%BB%A3%E7%A0%81)
## 词法分析配置

* [配置对象](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#readonlyparseoption)
    * [为什么配置是只读的](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%BA%E4%BB%80%E4%B9%88%E9%85%8D%E7%BD%AE%E6%98%AF%E5%8F%AA%E8%AF%BB%E7%9A%84)
    * [可以配置哪些功能](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E5%8F%AF%E4%BB%A5%E9%85%8D%E7%BD%AE%E5%93%AA%E4%BA%9B%E5%8A%9F%E8%83%BD)
* [辅助配置类](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%BE%85%E5%8A%A9%E7%B1%BB-parseoption-%E5%92%8C-parseoptionextension)
* [禁止能力](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E7%A6%81%E6%AD%A2%E8%83%BD%E5%8A%9B) 
    * [数组表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E6%95%B0%E7%BB%84%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [条件表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E6%9D%A1%E4%BB%B6%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [对象成员表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E8%AE%BF%E9%97%AE%E5%AF%B9%E8%B1%A1%E6%88%90%E5%91%98%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [索引表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9%E7%B4%A2%E5%BC%95%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90)
    * [In表达式](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E4%B8%8D%E5%85%81%E8%AE%B8%E5%AF%B9in%E8%A1%A8%E8%BE%BE%E5%BC%8F%E8%BF%9B%E8%A1%8C%E5%88%86%E6%9E%90%E8%A7%A3%E6%9E%90) 
* [禁用数值转换](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E7%A6%81%E7%94%A8%E6%95%B0%E5%80%BC%E8%BD%AC%E6%8D%A2-%E4%B8%8D%E6%8E%A8%E8%8D%90%E7%A6%81%E7%94%A8%E6%AD%A4%E7%89%B9%E6%80%A7)
* [自定义一元操作符](https://github.com/tupac-amaru/yacep/wiki/%5Bzh_CN%5DIParser-Configuration#%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%80%E5%85%83%E6%93%8D%E4%BD%9C%E7%AC%A6)

# English
_TBD_