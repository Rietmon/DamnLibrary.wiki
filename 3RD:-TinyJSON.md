Each type has an extension method `Encode()`. It will return a simple JSON string.  
Example:
```c#
SomeStruct someStruct = new SomeStruct();
string json = someStruct.Encode();
```
Result:
```json
{"Id": 0, "IsResponse": false, "Type": null}
```
  
If add `true` to method invocation `Encode(true)` result will be more pretty and readable.  
```c#
SomeStruct someStruct = new SomeStruct();
string json = someStruct.Encode(true);
```
Result:
```json
{
  "Id": 0,
  "IsResponse": false,
  "Type": null
}
```
  
To decode from `string` to any object you can use `Decode<T>()` or `Decode(typeof(*Your_Type*))`.  
First variant will return `T`, second will return `object` which you can cast to needed type.  
Example:  
``` c#
SomeStruct someStruct = json.Decode<SomeStruct>();
```
or
``` c#
object someStructObject = json.Decode(typeof(SomeStruct));
SomeStruct someStruct = (SomeStruct)someStructObject;
```