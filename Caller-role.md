### Callee proxy

As demonstrated in the [[Getting Started with Caller]] page, callee proxy allows you to call callee methods of a WAMP realm, by declaring an interface with methods decorated with a [WampProcedure] attribute.

The interface must be public.

The following features are supported:
* Async method support. A method returning a Task<> can be awaited. Example:
```csharp
public interface IArgumentsService
{
    [WampProcedure("com.arguments.ping")]
    void Ping();

    [WampProcedure("com.arguments.add2")]
    int Add2(int a, int b);

    [WampProcedure("com.arguments.stars")]
    string Stars(string nick = "somebody", int stars = 0);

    [WampProcedure("com.arguments.orders")]
    string[] Orders(string product, int limit = 5);

    [WampProcedure("com.arguments.ping")]
    Task PingAsync();

    [WampProcedure("com.arguments.add2")]
    Task<int> Add2Async(int a, int b);

    [WampProcedure("com.arguments.stars")]
    Task<string> StarsAsync(string nick = "somebody", int stars = 0);

    [WampProcedure("com.arguments.orders")]
    Task<string[]> OrdersAsync(string product, int limit = 5);
}
```

Call example:
```csharp
proxy.Ping();
Console.WriteLine("Pinged!");

int result = await proxy.Add2Async(2, 3);
Console.WriteLine("Add2: {0}", result);

var starred = await proxy.StarsAsync();
Console.WriteLine("Starred 1: {0}", starred);

starred = await proxy.StarsAsync(nick: "Homer");
Console.WriteLine("Starred 2: {0}", starred);

starred = await proxy.StarsAsync(stars: 5);
Console.WriteLine("Starred 3: {0}", starred);

starred = await proxy.StarsAsync(nick: "Homer", stars: 5);
Console.WriteLine("Starred 4: {0}", starred);

string[] orders = await proxy.OrdersAsync("coffee");
Console.WriteLine("Orders 1: {0}", string.Join(", ", orders));

orders = await proxy.OrdersAsync("coffee", limit: 10);
Console.WriteLine("Orders 2: {0}", string.Join(", ", orders));
```

* Out/ref parameters: For synchronous methods, out/ref parameters are supported. Note: this is not supported for asynchronous methods. Example:
```csharp
public interface IComplexResultService
{
    [WampProcedure("com.myapp.add_complex")]
    void AddComplex(int a, int ai, int b, int bi, out int c, out int ci);
}
```
Call example:
```csharp
int ci;
int c;
proxy.AddComplex(2, 3, 4, 5, out c, out  ci);
```

* Multi-valued results: in order to get an multivalued array from the RESULT/YIELD WAMPv2 message, set the return value of the rpc method to an array and place above it a [return: WampResult(CollectionResultTreatment.Multivalued)] attribute. Example:
```csharp
public interface IMultivaluedResultService
{
    [WampProcedure("com.myapp.split_name")]
    [return: WampResult(CollectionResultTreatment.Multivalued)]
    string[] SplitName(string fullname);
}
```
Call example:
```csharp
string[] splitted = proxy.SplitName("Homer Simpson");
```

* Exception support: catch a WampException in order to treat a ERROR message.