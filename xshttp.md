## 1.使用方式

```
var http=require("xshttp");
或
require("xshttp",function(http){

});
或
define(["xshttp"],function(http){

});
```


### 通过option方式

```
var option={
    url:"Hello/say",
    method:"get",
    params:{
        
    },
    ok:function(){
    
    },
    fail:function(){
    
    }
};

http(option).done();
```

---
### 通过函数设置的方式
**注意**：
1. 参数与函数是一一对应的。
2. 两种调用方式必都以"==.done()=="结束。

```
http()
.url("Hello/say").method("get").params({})
.ok(function(){

})
.fail(function(){

})
.done();

```

## 2.基本参数说明

### url
【String】设置访问的地址

### method
【String】设置请求方法：get、post、put、delete等

### params
【对象】设置请求参数，为对象的属性会被转换成字符串。

### headers
【对象】设置请求头。

### async
【boolean】设置是否异步，默认true。

### multiPart
【boolean】设置是否同multiPart表单提交，默false。

### handleType
【String】设置响应结果的处理类型：json，text。默认json。

### ok
【function】成功的回调。

```
function(result,xhr){

}
```

### fail
【function】失败的回调。

```
function(err){

}
```

### uploadStart
【function】文件上传开始的回调。

### uploadProgress
【function】文件上传中的回调。

### uploadOk
【function】文件上传成功的回调。


### uploadError
【function】文件上传失败的回调。

### uploadEnd
【function】文件上传结束的回调,不论成功与否。

### _beforeOpenHook
【function】打开连接前的回调。通过http._beforeOpenHook可设置全局回调。

```
var _beforeOpenHook = function(option, callback,xhr) {
	callback();
};
```
**注意**：只有调用callback(),才会继续进行请求。


### _onOkResponseHook
【function】成功请求、调用ok之前的回调。通过http._onOkResponseHook可设置全局回调。

```
var _onOkResponseHook = function(result, option, callback, xhr) {
	callback(result);
};
```
**注意**：只有调用callback(result),才会继续调用ok回调。


### _onFailResponseHook
【function】请求失败、调用fail之前的回调。通过http._onFailResponseHook可设置全局回调。

```
var _onFailResponseHook = function(option, callback, xhr,extraErrorType) {
	callback(undefined);
};
```
**说明**：
1. callback(undefined)：表示进行默认fail回调。
2. callback(false)：不会进后面的fail回调。
3. callback(result)：会进行ok回调，回调结果是result。
4. extraErrorType=="parse-json-error"：表示转换成json时出错。