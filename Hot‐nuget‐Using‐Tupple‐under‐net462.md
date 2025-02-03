# Using Tupple with .net4.6.2
In a vanilla project generic Tupples like (int,int) are unknown to the system.
in order to use it you'll have to add 
```xml
<PackageReference Condition="'$(TargetFramework)'=='net462'" Include="System.ValueTuple" Version="4.5.0" />
```
to the .csproj file. 