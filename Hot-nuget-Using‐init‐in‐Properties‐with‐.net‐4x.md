# Using init in Properties
This syntax: 
```c#
int iSomeProperty {get;init;}
```
is not supported in vanilla project.
To get support you have to use:
```xml
<PackageReference Condition="$(TargetFramework.StartsWith(net4))" Include="IsExternalInit" Version="1.0.3">
```
in the project-file