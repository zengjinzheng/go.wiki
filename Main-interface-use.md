## Marshal/Unmarshal basic use

Test Structure
```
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

//Marshal returns the JSON encoding of v
func Marshal(v interface{}) ([]byte, error)
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   b, err := json.Marshal(t1)
   if err == nil{
      fmt.Println(string(b))
   }
```
// MarshalToString convenient method to write as string instead of []byte
func MarshalToString(v interface{}) (string, error) 
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   s, err := json.MarshalToString(t1)
   if err == nil{
      fmt.Println(s)
      // {"Id":100,"Name":"Allen","EmbedStruct":{"EmbedMap":{"key1":"value1"},"EmbedArray":[200,300]}}
   }
```
//MarshalIndent same as json.MarshalIndent. Prefix is not supported.
MarshalIndent(v interface{}, prefix, indent string) ([]byte, error)
```
eg:
   b, err := c.MarshalIndent(t1, "", "  ")
   if err == nil{
      fmt.Println(string(b))
      //{
      //  "Id": 100,
      //  "Name": "Allen",
      //  "EmbedStruct": {
      //    "EmbedMap": {
      //      "key1": "value1"
      //    },
      //    "EmbedArray": [
      //      200,
      //      300
      //    ]
      //  }
      //}
   }
```
// Unmarshal parses the JSON-encoded data and stores the result in the value pointed to by v.
func Unmarshal(data []byte, v interface{}) error
```
eg:
   t2 := testStruct1{}
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   err := json.Unmarshal([]byte(`{"Id":2,"Name":"M","EmbedStruct":{"EmbedMap":{"k1":"v1"},"EmbedArray":[1,2]}}`),&t2)
   if err == nil{
      fmt.Println(t2)
      // {2 M {map[k1:v1] [1 2]}}
   }
```
//UnmarshalFromString is a convenient method to read from string instead of []byte
UnmarshalFromString(str string, v interface{}) error
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   err := json.UnmarshalFromString(`{"Id":2,"Name":"M","EmbedStruct":{"EmbedMap":{"k1":"v1"},"EmbedArray":[1,2]}}`, &t2)
   if err == nil{
      fmt.Println(t2)
      // {2 M {map[k1:v1] [1 2]}}
   }
```
//Instead of a json/encoding Decoder, an Decoder is returned
NewEncoder(writer io.Writer) *Encoder
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   buf := bytes.NewBuffer([]byte{})
   enc := json.NewEncoder(buf)
```
//Encode encode interface{} as JSON to io.Writer
Encode(val interface{}) error
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   buf := bytes.NewBuffer([]byte{})
   enc := json.NewEncoder(buf)
   err := enc.Encode(t1)
   if err == nil{
      fmt.Println(buf.String())
      //{"Id":100,"Name":"Allen","EmbedStruct":{"EmbedMap":{"key1":"value1"},"EmbedArray":[200,300]}}
   }
```



