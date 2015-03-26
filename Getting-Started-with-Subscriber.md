_**Note**: WampSharp WAMP v2 support is still in development, not stable yet_

_**Note**: You need [NuGet](http://www.nuget.org) for this tutorial_

#### Before you start

See [[Getting started with WAMPv2]] and create a WampChannel/WampHost your subscriber will use.

### About Subscriber role

WAMPv2 defines a Subscriber role, that is a role that can subscribe to a WAMP realm's topic. The subscriber will be notified about events published to the topic by publishers.

WampSharp supports two methods for consuming the subscriber role.

#### WampSubject

The WampSubject is the easiest way to subscribe to a topic of a WAMP router.

In order to use it, call the GetSubject method of the Services property  
of the IWampRealm/IWampRealmProxy instance with a generic type representing the type expected to be received from the router.

##### Router sample

```csharp
using System;
using WampSharp.V2;
using WampSharp.V2.Realm;

namespace MyNamespace
{
    internal class Program
    {
        public static void Main(string[] args)
        {
            const string serverAddress = "ws://127.0.0.1:8080/ws";

            DefaultWampHost host = new DefaultWampHost(serverAddress);

            host.Open();

            IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");

            int received = 0;
            IDisposable subscription = null;
            
            subscription =
                realm.Services.GetSubject<int>("com.myapp.topic1")
                     .Subscribe(x =>
                         {
                             Console.WriteLine("Got Event: " + x);

                             received++;

                             if (received > 5)
                             {
                                 Console.WriteLine("Closing ..");
                                 subscription.Dispose();
                             }
                         });

            Console.ReadLine();
        }
    }
}
```

##### Client sample
 
```csharp
using System;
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

            int received = 0;
            IDisposable subscription = null;
            
            subscription =
                realmProxy.Services.GetSubject<int>("com.myapp.topic1")
                     .Subscribe(x =>
                         {
                             Console.WriteLine("Got Event: " + x);

                             received++;

                             if (received > 5)
                             {
                                 Console.WriteLine("Closing ..");
                                 subscription.Dispose();
                             }
                         });

            Console.ReadLine();
        }
    }
}
```

#### Attribute based pub/sub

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

#### Raw subscriber

Like other roles, subscriber also has a raw version.

Usage:

Router sample:

```csharp
using System;
using System.Collections.Generic;
using WampSharp.Core.Serialization;
using WampSharp.V2;
using WampSharp.V2.Core.Contracts;
using WampSharp.V2.PubSub;
using WampSharp.V2.Realm;

namespace MyNamespace
{
    internal class Program
    {
        public static void Main(string[] args)
        {
            const string serverAddress = "ws://127.0.0.1:8080/ws";

            DefaultWampHost host = new DefaultWampHost(serverAddress);

            IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");

            IWampTopic topic =
                realm.TopicContainer.GetOrCreateTopicByUri("com.myapp.topic1");

            MySubscriber subscriber = new MySubscriber();

            IDisposable subscription = topic.Subscribe(subscriber);

            host.Open();

            Console.ReadLine();
        }
    }

    internal class MySubscriber : IWampRawTopicRouterSubscriber
    {
        public void Event<TMessage>(IWampFormatter<TMessage> formatter, long publicationId, PublishOptions options)
        {
            Console.WriteLine("Got event with publication id: " + publicationId);
        }

        public void Event<TMessage>(IWampFormatter<TMessage> formatter, long publicationId, PublishOptions options, TMessage[] arguments)
        {
            int number = formatter.Deserialize<int>(arguments[0]);

            Console.WriteLine("Got event " + number + " with publication id: " + publicationId);
        }

        public void Event<TMessage>(IWampFormatter<TMessage> formatter, long publicationId, PublishOptions options, TMessage[] arguments,
                                    IDictionary<string, TMessage> argumentsKeywords)
        {
            int number = formatter.Deserialize<int>(arguments[0]);

            Console.WriteLine("Got event " + number + " with publication id: " + publicationId);
        }
    }
}
```

Client sample:
```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using WampSharp.Core.Serialization;
using WampSharp.V2;
using WampSharp.V2.Client;
using WampSharp.V2.Core.Contracts;
using WampSharp.V2.PubSub;
using WampSharp.V2.Realm;

namespace MyNamespace
{
    internal class Program
    {
        public static void Main(string[] args)
        {
            const string serverAddress = "ws://127.0.0.1:8080/ws";

            DefaultWampChannelFactory factory = new DefaultWampChannelFactory();

            IWampChannel channel = 
                factory.CreateJsonChannel(serverAddress, "realm1");

            Task openTask = channel.Open();

            openTask.Wait(TimeSpan.FromSeconds(5));

            IWampTopicProxy topicProxy = 
                channel.RealmProxy.TopicContainer.GetTopicByUri("com.myapp.topic1");

            Task<IDisposable> subscribeTask = 
                topicProxy.Subscribe(new MySubscriber(), new SubscribeOptions());

            Console.ReadLine();
        }
    }

    internal class MySubscriber : IWampRawTopicClientSubscriber
    {
        public void Event<TMessage>(IWampFormatter<TMessage> formatter, long publicationId, EventDetails details)
        {
            Console.WriteLine("Got event with publication id: " + publicationId);
        }

        public void Event<TMessage>(IWampFormatter<TMessage> formatter, long publicationId, EventDetails details, TMessage[] arguments)
        {
            int number = formatter.Deserialize<int>(arguments[0]);

            Console.WriteLine("Got event " + number + " with publication id: " + publicationId);
        }

        public void Event<TMessage>(IWampFormatter<TMessage> formatter, long publicationId, EventDetails details, TMessage[] arguments,
                                    IDictionary<string, TMessage> argumentsKeywords)
        {
            int number = formatter.Deserialize<int>(arguments[0]);

            Console.WriteLine("Got event " + number + " with publication id: " + publicationId);
        }
    }
}
```

#### See also

* [[Subscriber role]] for more information about WampSharp subscriber implementation.