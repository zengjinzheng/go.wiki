## IndentionStep 简单应用
```
```
## MarshalFloatWith6Digits 简单应用
```
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)
//逻辑值为true时起作用
json := jsoniter.Config{MarshalFloatWith6Digits: true}.Froze()

//使浮点数序列化时保留6位小数
str, err := json.MarshalToString(float32(1.23456789))
if err == nil{
   fmt.Println(str)
} 
```
输出：1.234568
## EscapeHTML 简单应用
指定序列化时是否对HTML进行转义处理
```
```
## SortMapKeys 简单应用
指定序列化输出时是否按照Key排序
```
```
## UseNumber 简单应用
```
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)
//逻辑值为true时起作用
json := jsoniter.Config{UseNumber: true}.Froze()

//将数字反序列化成json.Number
str, err := json.UnmarshalFromString("123", &obj))
var obj interface{}
if err == nil{
   fmt.Println(obj)
} 
```
输出：json.Number("123")
## DisallowUnknownFields 简单应用
指定反序列化时如果遇到未知字段时是否进行报错
```
```
## TagKey 简单应用
指定序列化时，key使用什么tag来指定key的定制序列化字符串，默认的TagKey为"json"
```
import (
        "fmt"
	"github.com/json-iterator/go"
)

type TestObject struct {
  Field string `orm:"field"`
}

//使用orm来指定key的定制序列化字符串
json := jsoniter.Config{TagKey: "orm"}.Froze()

//指定序列化时，key使用orm来指定key的定制序列化字符串
str, err := json.MarshalToString(TestObject{"hello"})
if err == nil{
   fmt.Println(str)
} 
```
输出：{"field":"hello"}
## OnlyTaggedField 简单应用
指定序列化时，是否只有打了Tag的字段才进行序列化
```
```
## ValidateJsonRawMessage 简单应用
指定是否开启原始JSON字符串序列化时的校验支持
```
```
## ObjectFieldMustBeSimpleString 简单应用
设置该选项后，将假定对象的字段都是简单字符串，不处理转义
```
```
## CaseSensitive 简单应用
反序列化时，是否开启大小写敏感
```
```