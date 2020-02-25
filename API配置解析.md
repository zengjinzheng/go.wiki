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

json := jsoniter.Config{MarshalFloatWith6Digits: true}.Froze()

//使浮点数序列化时保留6位小数
str, err := json.MarshalToString(float32(1.23456789))
if err == nil{
   fmt.Println(str)
} 
```
输出：1.234568