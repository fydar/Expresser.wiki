`CompiledExpression` uses `ExpressionSyntax` to compile strings and evaluate the `Tokens` that `ExpressionSyntax` outputs.

# Example

In this example, we use `ExpressionSyntax` to pretty-print an expression.

```csharp
using System;
using Expresser;

public class Program
{
    public static void Main(string[] args)
    {
        var syntax = new ExpressionSyntax("0.1*Width");

        Console.WriteLine (syntax); // 0.1 * Width
    }
}
```
