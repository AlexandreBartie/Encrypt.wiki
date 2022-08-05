# Description

This function returns the avatar image saved in Gravatar site, including the optional size to bring different avatar sizes. Default is 80.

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

## Using specified size (120)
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