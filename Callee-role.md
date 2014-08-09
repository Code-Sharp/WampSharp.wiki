### Reflection base callee

As demonstrated in the [[Getting Started with Callee]] page, reflection base callee allows you to register classes instances with method decorated with a [WampProcedure] attribute as remote procedure operation to a WAMP realm.

Both placing attributes on a class method and placing attributes on an interface implemented by the class are supported.

The following features are supported:
* Default parameter values: a method can have default value parameters. These will be used in case the user sends only part of the method's parameters. Example:
```csharp
public interface IArgumentsService
{
    [WampProcedure("com.arguments.stars")]
    string Stars(string nick = "somebody", int stars = 0);
}
```
* Async method support. A method returning a Task<> will be awaited. Example:
```csharp
public class SlowSquareService
{
    [WampProcedure("com.math.slowsquare")]
    public async Task<int> SlowSquare(int x)
    {
        await Task.Delay(1000);
        return x * x;
    }

    [WampProcedure("com.math.square")]
    public int Square(int x)
    {
        return x * x;
    }
}
```
* Out/ref parameters: For synchronous methods, out/ref parameters are supported. Note: this is not supported for asynchronous methods. Example:
```csharp
public class ComplexResultService
{
    [WampProcedure("com.myapp.add_complex")]
    public void AddComplex(int a, int ai, int b, int bi, out int c, out int ci)
    {
        c = a + b;
        ci = ai + bi;
    }
}
```
* Multi-valued results: in order to return an multivalued array in the RESULT/YIELD WAMPv2 message, return an array from a rpc method and place above it a [return: WampResult(CollectionResultTreatment.Multivalued)] attribute. Example:
```csharp
public class MultivaluedResultService
{
    [WampProcedure("com.myapp.split_name")]
    [return: WampResult(CollectionResultTreatment.Multivalued)]
    public string[] SplitName(string fullname)
    {
        string[] splitted = fullname.Split(' ');
        return splitted;
    }
}
```
* Exception support: throw a WampException/WampRpcRuntimeException in order to send a ERROR message.