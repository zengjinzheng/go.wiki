   创建某个序列化/反序列化配置对应的API，jsoniter中内置了三种配置，分别为ConfigDefault、
ConfigCompatibleWithStandardLibrary和ConfigFastest，也可以自己定义一个Config，用来定
制自己的序列化/反序列化配置。序列化/反序列化接口API通过调用Config的Frozen()方法得到。如
果直接调用jsoniter包的序列化/反序列化等接口，实际上是使用了ConfigDefault配置的接口。
## IndentionStep 简单应用
指定序列化输出的缩进空格数
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)

buf := &bytes.Buffer{}
//指定序列化输出的缩进2个空格数
stream := jsoniter.NewStream(jsoniter.Config{IndentionStep: 2}.Froze(), buf, 4096)
stream.WriteArrayStart()
stream.WriteInt(1)
stream.WriteMore()
stream.WriteInt(2)
stream.WriteArrayEnd()
stream.Flush()
fmt.Println(buf.String())
```
输出："[\n  1,\n  2\n]"
## MarshalFloatWith6Digits 简单应用
使浮点数序列化时是否保留6位小数
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)
//使浮点数序列化时保留6位小数
json := jsoniter.Config{MarshalFloatWith6Digits: true}.Froze()

str, err := json.MarshalToString(float32(1.23456789))
if err == nil{
   fmt.Println(str)
} 
```
输出：1.234568
## EscapeHTML 简单应用
指定序列化时是否对HTML进行转义处理
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)

buf := &bytes.Buffer{}
encoder := jsoniter.NewEncoder(buf)
//指定序列化时不对HTML进行转义处理
encoder.SetEscapeHTML(false)
encoder.Encode([]int{1})
fmt.Println(buf.String())
```
输出："[1]\n"
## SortMapKeys 简单应用
指定序列化输出时是否按照Key排序
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)

type CustomEncoderAttachmentTestStruct struct {
	Value int32 `json:"value"`
}

type CustomEncoderAttachmentTestStructEncoder struct {}

func (c *CustomEncoderAttachmentTestStructEncoder) Encode(ptr unsafe.Pointer, stream *jsoniter.Stream) {
	attachVal, ok := stream.Attachment.(int)
	stream.WriteRaw(`"`)
	stream.WriteRaw(fmt.Sprintf("%t %d", ok, attachVal))
	stream.WriteRaw(`"`)
}

func (c *CustomEncoderAttachmentTestStructEncoder) IsEmpty(ptr unsafe.Pointer) bool {
	return false
}

jsoniter.RegisterTypeEncoder("test.CustomEncoderAttachmentTestStruct", &CustomEncoderAttachmentTestStructEncoder{})
expectedValue := 17
buf := &bytes.Buffer{}
//指定序列化输出时按照Key排序
stream := jsoniter.NewStream(jsoniter.Config{SortMapKeys: true}.Froze(), buf, 4096)
stream.Attachment = expectedValue
val := map[string]CustomEncoderAttachmentTestStruct{"a": {}}
stream.WriteVal(val)
stream.Flush()
fmt.Println(buf.String())
```
输出："{\"a\":\"true 17\"}
## UseNumber 简单应用
将数字反序列化成json.Number，即数字对应的字符串类型
```go
package main

import (
        "fmt"
        "encoding/json"
	"github.com/json-iterator/go"
)
//逻辑值为true时起作用
json := jsoniter.Config{UseNumber: true}.Froze()

str, err := json.UnmarshalFromString("123", &obj))
var obj interface{}
if err == nil{
   fmt.Println(obj)
} 
```
输出：json.Number("123")
## DisallowUnknownFields 简单应用
指定反序列化时如果遇到未知字段时是否进行报错
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)

type TestObject struct{}
var obj TestObject
decoder := jsoniter.NewDecoder(bytes.NewBufferString(`{"field1":100}`))
// 指定反序列化时如果遇到未知字段时报错
decoder.DisallowUnknownFields()
if decoder.Decode(&obj) == false{
   fmt.Println("报错")
}
else{
  fmt.Println(“不报错”)
}
```
输出：报错
## TagKey 简单应用
指定序列化时，key使用什么tag来指定key的定制序列化字符串，默认的TagKey为"json"
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)

type TestObject struct {
  Field string `orm:"field"`
}

//使用orm来指定key的定制序列化字符串
json := jsoniter.Config{TagKey: "orm"}.Froze()
str, err := json.MarshalToString(TestObject{"hello"})
if err == nil{
   fmt.Println(str)
} 
```
输出：{"field":"hello"}
## OnlyTaggedField 简单应用
指定序列化时，是否只有打了Tag的字段才进行序列化
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)

obj := onlyTaggedFieldStruct{
    A:      "a",
    B:      "b",
    FSimpl: F{G: "g", H: "h"},
    ISimpl: I{J: "j", K: "k"},
    FPtr:   &F{G: "g", H: "h"},
    IPtr:   &I{J: "j", K: "k"},
    F:      F{G: "g", H: "h"},
    I:      &I{J: "j", K: "k"},
}
//设置只有打了Tag的字段才进行序列化
output, err := jsoniter.Config{OnlyTaggedField: true}.Froze().Marshal(obj)
if err == nil{
   m := make(map[string]interface{})
   err = jsoniter.Unmarshal(output, &m)
   if err == nil{
      fmt.Println(m)
   }
}
```
输出：map[string]interface {}{"a":"a", "f_ptr":map[string]interface {}{"g":"g"}, "f_simpl":map[string]interface {}{"g":"g"}, "g":"g", "j":"j"}
## ValidateJsonRawMessage 简单应用
指定是否开启原始JSON字符串序列化时的校验支持
```go

```
## ObjectFieldMustBeSimpleString 简单应用
设置该选项后，将假定对象的字段都是简单字符串，不处理转义
```
```
## CaseSensitive 简单应用
反序列化时，是否开启大小写敏感
```go
package main

import (
        "fmt"
	"github.com/json-iterator/go"
)
	
type caseSensitiveStruct struct {
  A string `json:"a"`
  B string `json:"b,omitempty"`
 C *C     `json:"C,omitempty"`
}

t1 := testStruct1{
	input:          `{"A":"foo","B":"bar"}`,
	expectedOutput: `{"a":"foo","b":"bar"}`,
       //开启大小写敏感
	caseSensitive:  true,
      }

val := caseSensitiveStruct{}
err := jsoniter.Config{CaseSensitive: t1.caseSensitive}.Froze().UnmarshalFromString(t1.input, &val)
if err == Nil{
   output, err := jsoniter.MarshalToString(val)
   if err == Nil{
      if t1.expectedOutput == output{
         fmt.Println("大小写不敏感")      
      }
      else{
        fmt.Println("大小写敏感")
      }
   }
}
```
输出：大小写敏感