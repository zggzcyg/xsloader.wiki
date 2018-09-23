## 1.define定义模块
以下content可以是任何类型，当content为==function时表示回调函数==。
### 使用形式：
1. define([deps],content)
2. define(content)
3. define(moduleName,[deps],content)
4. define(moduleName,content)

```
define(["moduleA"],function(A){

});
```

---
## 2.define.then

```
define(...).then({
    "onError":function(err){
    
    },
    "orderDep":false
});
```
1. onError错误回调
2. orderDep表示是否按照顺序加载依赖，默false。

---
## 3.require
### 使用形式：
1. require("moduleName"),获取已经加载的模块；如果没有加载过，会抛出异常。
2. require.has(...)是否含有指定的所有模块，如var exists = require.has("a","b","c");
3. require([deps],function(dep1,dep2,...){})

---
## 4.require.then

```
require(...).then({
    "onError":function(err){
    
    },
    "orderDep":false
});
```
1. onError错误回调
2. orderDep表示是否按照顺序加载依赖，默false。

---
## 5.this与_invoker_
回调函数(包括pluginMain函数)的this对象、模块对象(为define(...Object))的_invoker_是一个对象，包含属性：
1. require，function,同require,但具有当前js文件的路径信息、从而可以使用正确的相对路径；
2. getUrl，function(relativeUrl,appendArgs)，appendArgs表示是否加上urlArgs参数(默认为true)：
- 1. 当没有提供relativeUrl时，获取当前模块的url路径；
- 2. 提供了relativeUrl时，获取相对于当前模块的url路径、获取path映射路径或绝对路径。
3. getAbsoluteUrl，function，获取当前模块的绝对路径；
4. getName，function，获取当前模块或插件的名称；
5. invoker，function，获取调用者的this对象(含有require(),getUrl()等等)

---
## 6.[deps]
格式[module1,module2,...,moduleX]
1. 版本模块:moduleX="group:project:version",如"cn.xishan:demo:1.0"。
2. 版本模块（默认版本）：moduleX="group:project"(需要配置默认版本,否则会报错)。
3. module名称：moduleX="myModule",其中myModule在paths或depsPaths中定义过、不以".js"结尾。
4. path路径(不可省略.js后缀)：如moduleX="/js/..../myModuleName.js"
5. 内嵌模块：module=[module1,module2],如果有一个为数组，如[[(orderDep),"m1","m2"],"m3","m4"],则[(orderDep),"m1","m2"]里的orderDep（默认为true）为true表示顺序加载

---
## 7.==重要说明==
1. 当js里只有一个define时，优先使用配置里定义的模块名、同时也保留define提供的名称。
2. 匿名define的模块名为对应路径或为配置里定义的模块名。
3. 模块路径应该都以".js"为后缀。