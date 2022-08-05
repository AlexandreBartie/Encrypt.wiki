```
## Using default size (80)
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
## Using specified size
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