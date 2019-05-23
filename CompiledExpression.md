# Example

Below is an example of constructing a CompiledExpression with a string and evaluating it.

```csharp
using System;
using Expresser;

public class Program
{
    public static void Main(string[] args)
    {
        var context = new MathContextBuilder()
            .WithTerm("Width", new StaticValueProvider(10))
            .Build();

        var expression = new CompiledExpression("0.1*Width", context);

        var result = expression.Evaluate();

        Console.WriteLine (expression);        // 0.1 * Width
        Console.WriteLine (result.ValueClass); // ValueClassifier.Float
        Console.WriteLine (result.FloatValue); // 1
    }
}
```
