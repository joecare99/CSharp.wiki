# Using Index & Range in net4.x
The .net4.x vanilla project Index & Range - shortcuts are not supported.
```C#
   var v = array[^1];
``` 

```xml
<PackageReference Condition="$(TargetFramework.StartsWith(net4))" Include="IndexRange" Version="1.0.3" />
```