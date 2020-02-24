```
// Test Structure
	type testStruct1 struct {
		Id int
		Name string
		EmbedStruct struct{
			EmbedMap map[string]string
			EmbedArray []int
		}
	}

t1 := testStruct1{
		Id:   100,
		Name: "Allen",
		EmbedStruct: struct {
			EmbedMap   map[string]string
			EmbedArray []int
		}{
			EmbedMap:map[string]string{"key1":"value1"},
			EmbedArray:[]int{200, 300},
		},
	}
```
### func Marshal(v interface{}) ([]byte, error)
//Marshal returns the JSON encoding of v
```
var json = jsoniter.ConfigCompatibleWithStandardLibrary
b, err := json.Marshal(t1)
if err == nil{
   fmt.Println(string(b))
```
### func Unmarshal(data []byte, v interface{}) error
// Unmarshal parses the JSON-encoded data and stores the result in the value pointed to by v.
```
t2 := testStruct1{}
var json = jsoniter.ConfigCompatibleWithStandardLibrary
err := json.Unmarshal([]byte(`{"Id":2,"Name":"M","EmbedStruct":{"EmbedMap":{"k1":"v1"},"EmbedArray":[1,2]}}`),&t2)
if err == nil{
   fmt.Println(t2)
   // {2 M {map[k1:v1] [1 2]}}
}
```

