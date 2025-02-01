# Working with SecureString 
See [Stackoverflow...](https://stackoverflow.com/questions/818704/how-to-convert-securestring-to-system-string)

```C#
var plaintextPwd = new System.Net.NetworkCredential("", <securestring with your encrypted password>).Password
```