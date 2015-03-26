### WampSubject

As demonstrated in the [[Getting Started with Subscriber]] page, WampSubject allows you to subscribe to a topic of a WAMP realm, given the type of the received events.

If specifying a generic type, only the first argument in the ARGUMENTS parameter of the EVENT message is deserialized.

Specifying no generic type will a return a IWampSubject, that is a IObservable of a IWampSerializedEvent. IWampSerializedEvent is an interface representing an incoming WAMP EVENT message. It has properties of type ISerializedValue that can be deserialized.

For example:

```csharp
using System;
using System.Linq;
using System.Reactive.Linq;
using Newtonsoft.Json;
using WampSharp.V2;
using WampSharp.V2.Client;

namespace MyNamespace
{
    internal class Program
    {
        public static void Main(string[] args)
        {
            DefaultWampChannelFactory factory =
                new DefaultWampChannelFactory();

            const string serverAddress = "ws://127.0.0.1:8080/ws";

            IWampChannel channel =
                factory.CreateJsonChannel(serverAddress, "realm1");

            channel.Open().Wait(5000);

            IWampRealmProxy realmProxy = channel.RealmProxy;

            var topic =
                realmProxy.Services.GetSubject("com.myapp.topic2")
                          .Select(x =>
                              {
                                  var arguments =
                                      x.Arguments.Select(argument => argument.Deserialize<int>()).ToArray();

                                  string c =
                                      x.ArgumentsKeywords["c"].Deserialize<string>();

                                  DPropertyClass d =
                                      x.ArgumentsKeywords["d"].Deserialize<DPropertyClass>();


                                  return new
                                      {
                                          arguments,
                                          argumentsKeywords = new
                                              {
                                                  c,
                                                  d
                                              }
                                      };
                              });

            IDisposable disposable =
                topic.Subscribe(x =>
                {
                    Console.WriteLine("Got event: args: [{0}], kwargs: {{ {1} }}",
                                      string.Join(", ", x.arguments),
                                      x.argumentsKeywords);
                });

            Console.ReadLine();

            disposable.Dispose();
        }
    }

    public class DPropertyClass
    {
        [JsonProperty("counter")]
        public int Counter { get; set; }

        [JsonProperty("foo")]
        public int[] Foo { get; set; }

        public override string ToString()
        {
            return string.Format("counter: {0}, foo: [{1}]", Counter, string.Join(", ", Foo));
        }
    }
}
```

### Attribute based pub/sub

Allows to use WAMPv2 pub/sub features in a similar fashion as reflection based rpc.

In order to use the feature from a subscriber, create a class with a method having a [WampTopic] attribute, Then call RegisterSubscriber of IWampRealmServiceProvider.

Example:

```csharp
public class MyClass
{
    [JsonProperty("counter")]
    public int Counter { get; set; }

    [JsonProperty("foo")]
    public int[] Foo { get; set; }

    public override string ToString()
    {
        return string.Format("counter: {0}, foo: [{1}]",
            Counter,
            string.Join(", ", Foo));
    }
}

public interface IMySubscriber
{
    [WampTopic("com.myapp.heartbeat")]
    void OnHeartbeat();

    [WampTopic("com.myapp.topic2")]
    void OnTopic2(int number1, int number2, string c, MyClass d);
}

public class MySubscriber : IMySubscriber
{
    public void OnHeartbeat()
    {
        long publicationId = WampEventContext.Current.PublicationId;
        Console.WriteLine("Got heartbeat (publication ID " + publicationId + ")");
    }

    public void OnTopic2(int number1, int number2, string c, MyClass d)
    {
        Console.WriteLine("Got event: number1:{0}, number2:{1}, c:{2}, d:{3}",
            number1, number2, c, d);
    }
}
```

Subscriber registration:
```csharp
public static async Task Run()
{
    DefaultWampChannelFactory factory = new DefaultWampChannelFactory();

    IWampChannel channel =
        factory.CreateJsonChannel("ws://localhost:8080/ws", "realm1");

    await channel.Open();

    Task<IAsyncDisposable> subscriptionTask = 
        channel.RealmProxy.Services.RegisterSubscriber(new MySubscriber());

    IAsyncDisposable asyncDisposable = await subscriptionTask;

    // call await asyncDisposable.DisposeAsync(); to unsubscribe from the topic.
}

```

>Note:  The samples are based on [this](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic/pubsub/complex) AutobahnJS sample


### WampEventContext

You can use in attribute based pub/sub subscribers WampEventContext.Current in order to get details about the current received event:

```csharp
public class MySubscriber
{
    [WampTopic("com.myapp.topic1")]
    public void OnTopic1(int counter)
    {
        WampEventContext context = WampEventContext.Current;

        Console.WriteLine("Got event, publication ID {0}, publisher {1}: {2}",
            context.PublicationId,
            context.EventDetails.Publisher,
            counter);
    }
}
```

>Note:  The sample is based on [this](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic/pubsub/options) AutobahnJS sample.