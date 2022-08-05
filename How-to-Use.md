## Add Package
```
dotnet add package Encrypt.String
```

## ToEncrypt()
```csharp
using Encrypt.String;

public class myClass
{
    public void myMethod(string text)
    {
        var crypt = text.ToEncrypt();
        
        \\ your code here

    }
}
```
## ToGravatar() using default size (80)
```csharp
using Encrypt.String;

public class myClass
{
    public void myMethod(string text)
    {
        var avatar = text.ToGravatar();
        
        \\ your code here

    }
}
```
## ToGravatar() using specified size
```csharp
using Encrypt.String;

public class myClass
{
    public void myMethod(string text)
    {
        var avatar = text.ToGravatar(size: 120);
        
        \\ your code here

    }
}
```
