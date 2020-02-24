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
### func Marshal(v interface{}) ([]byte, error)
//Marshal returns the JSON encoding of v
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   b, err := json.Marshal(t1)
   if err == nil{
      fmt.Println(string(b))
   }
```
### func MarshalToString(v interface{}) (string, error)
// MarshalToString convenient method to write as string instead of []byte 
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   s, err := json.MarshalToString(t1)
   if err == nil{
      fmt.Println(s)
      // {"Id":100,"Name":"Allen","EmbedStruct":{"EmbedMap":{"key1":"value1"},"EmbedArray":[200,300]}}
   }
```
### MarshalIndent(v interface{}, prefix, indent string) ([]byte, error)
//MarshalIndent same as json.MarshalIndent. Prefix is not supported.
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
### func Unmarshal(data []byte, v interface{}) error
// Unmarshal parses the JSON-encoded data and stores the result in the value pointed to by v.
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
### UnmarshalFromString(str string, v interface{}) error
//UnmarshalFromString is a convenient method to read from string instead of []byte
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   err := json.UnmarshalFromString(`{"Id":2,"Name":"M","EmbedStruct":{"EmbedMap":{"k1":"v1"},"EmbedArray":[1,2]}}`, &t2)
   if err == nil{
      fmt.Println(t2)
      // {2 M {map[k1:v1] [1 2]}}
   }
```
## Encoder/Decoder basic use
### NewEncoder(writer io.Writer) *Encoder
//Instead of a json/encoding Decoder, an Decoder is returned
```
eg:
   var json = jsoniter.ConfigCompatibleWithStandardLibrary
   buf := bytes.NewBuffer([]byte{})
   enc := json.NewEncoder(buf)
```
### Encode(val interface{}) error
//Encode encode interface{} as JSON to io.Writer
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



