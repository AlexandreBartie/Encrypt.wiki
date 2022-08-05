## Add Package
```
dotnet add package Encrypt.String
```

## ToEncrypt()
``vvv``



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

