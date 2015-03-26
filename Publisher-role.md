### WampSubject

As demonstrated in the [[Getting Started with Publisher]] page, WampSubject allows you to publish to a topic of a WAMP realm, with the type of the sent events.

If specifying a generic type, the ARGUMENTS parameter of the EVENT message will contain the single parameter OnNext receives.

Specifying no generic type will a return a IWampSubject, that is a IObserver of a IWampEvent. IWampEvent is an interface representing an outgoing WAMP PUBLISH message. It has properties that represent PUBLISH message arguments.

For example:

```csharp
const string serverAddress = "ws://127.0.0.1:8080/ws";

DefaultWampHost host = new DefaultWampHost(serverAddress);

host.Open();

Console.WriteLine("Press enter after a subscriber subscribes to com.myapp.topic1");

Console.ReadLine();

IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");

IWampSubject subject =
    realm.Services.GetSubject("com.myapp.topic2");

int counter = 0;
Random random = new Random();

IObservable<long> timer =
    Observable.Timer(TimeSpan.FromMilliseconds(0),
                     TimeSpan.FromMilliseconds(1000));

IDisposable disposable =
    timer.Subscribe(x =>
        {
            var obj = new
                {
                    counter = counter,
                    foo = new int[] {1, 2, 3}
                };

            WampEvent @event = new WampEvent()
                {
                    Options = new PublishOptions(),
                    Arguments = new object[] {random.Next(0, 100), 23},
                    ArgumentsKeywords = new Dictionary<string, object> {{"c", "Hello"}, {"d", obj}}
                };

            try
            {
                subject.OnNext(@event);
                Console.WriteLine("events published");
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex);
            }

            counter += 1;
        });

Console.ReadLine();
```

##Raw api

If you want to get feedbacks for publications, you can use publisher raw api.
In order to use it in client side, access the RealmProxy of your WampChannel and then access its TopicContainer property in order to obtain a WampTopicProxy to your topic. Then call Publish with PUBLISH parameters.

Client side sample:

```csharp
const string serverAddress = "ws://127.0.0.1:8080/ws";

DefaultWampChannelFactory channelFactory = new DefaultWampChannelFactory();

IWampChannel channel = channelFactory.CreateJsonChannel(serverAddress, "realm1");

await channel.Open();

int counter = 0;

IWampTopicProxy topicProxy = 
    channel.RealmProxy.TopicContainer.GetTopicByUri("com.myapp.topic1");

IObservable<long> timer =
    Observable.Timer(TimeSpan.FromMilliseconds(0),
                     TimeSpan.FromMilliseconds(1000));

timer.Subscribe(async x =>
    {
        Task<long?> publishTask =
            topicProxy.Publish
                (new PublishOptions
                    {
                        Acknowledge = true,
                        DiscloseMe = true
                    },
                 new object[] {counter});

        try
        {
            long? publicationId = await publishTask;

            if (publicationId != null)
            {
                Console.WriteLine("Event published with publication ID " + publicationId);
            }
        }
        catch (WampException ex)
        {
            Console.WriteLine("An error occured while publishing event: " +
                              ex);
        }
    });
```

In order to use it server side:
Obtain the realm by accessing the RealmContainer property of your WampHost, then access its TopicContainer property in order to access the topic by its uri, then call publish with desired parameters.

```csharp
const string serverAddress = "ws://127.0.0.1:8080/ws";

DefaultWampHost host = new DefaultWampHost(serverAddress);

IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");
IWampTopic topic = realm.TopicContainer.CreateTopicByUri("com.myapp.topic1", true);

host.Open();

IObservable<long> timer =
    Observable.Timer(TimeSpan.FromMilliseconds(0),
                     TimeSpan.FromMilliseconds(1000));

int counter = 0;

timer.Subscribe(x =>
    {
        try
        {
            long publicationId =
                topic.Publish
                    (WampObjectFormatter.Value,
                     new PublishOptions(),
                     new object[] {counter});

            Console.WriteLine("Event published with publication ID " + publicationId);
        }
        catch (WampException ex)
        {
            Console.WriteLine("An error occured while publishing event: " +
                              ex);
        }
    });
```

Or an alternative:

```csharp
const string serverAddress = "ws://127.0.0.1:8080/ws";

DefaultWampHost host = new DefaultWampHost(serverAddress);

host.Open();

IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");

IObservable<long> timer =
    Observable.Timer(TimeSpan.FromMilliseconds(0),
                     TimeSpan.FromMilliseconds(1000));

int counter = 0;

timer.Subscribe(x =>
    {
        try
        {
            long publicationId =
                realm.TopicContainer.Publish
                    (WampObjectFormatter.Value,
                     new PublishOptions(),
                     "com.myapp.topic1",
                     new object[] {counter});

            Console.WriteLine("Event published with publication ID " + publicationId);
        }
        catch (WampException ex)
        {
            Console.WriteLine("An error occured while publishing event: " +
                              ex);
        }
    });
```

### Attribute based pub/sub

#### Attribute based pub/sub

Allows to use WAMPv2 pub/sub features in a similar fashion as reflection rpc.

In order to use it from a publisher, create a class containing an event decorated with a [WampTopic] attribute. Then register an instance of the class using the RegisterPublisher method of IWampRealmServiceProvider. The arguments published to the event will be treated as the arguments keywords of the publication.

Example: Publisher class:
```csharp
public class MyClass
{
    [JsonProperty("counter")]
    public int Counter { get; set; }

    [JsonProperty("foo")]
    public int[] Foo { get; set; }
}

public delegate void MyPublicationDelegate(int number1, int number2, string c, MyClass d);

public interface IMyPublisher
{
    [WampTopic("com.myapp.heartbeat")]
    event Action Heartbeat; 

    [WampTopic("com.myapp.topic2")]
    event MyPublicationDelegate MyEvent;
}

public class MyPublisher : IMyPublisher
{
    private readonly Random mRandom = new Random();
    private IDisposable mSubscription;

    public MyPublisher()
    {
        mSubscription = Observable.Timer(TimeSpan.FromSeconds(0),
            TimeSpan.FromSeconds(1)).Select((x, i) => i)
            .Subscribe(x => OnTimer(x));
    }

    private void OnTimer(int value)
    {
        RaiseHeartbeat();

        RaiseMyEvent(mRandom.Next(0, 100),
            23,
            "Hello",
            new MyClass()
            {
                Counter = value,
                Foo = new int[] {1, 2, 3}
            });
    }

    private void RaiseHeartbeat()
    {
        Action handler = Heartbeat;
        
        if (handler != null)
        {
            handler();
        }
    }

    private void RaiseMyEvent(int number1, int number2, string c, MyClass d)
    {
        MyPublicationDelegate handler = MyEvent;
        
        if (handler != null)
        {
            handler(number1, number2, c, d);
        }
    }

    public event Action Heartbeat;

    public event MyPublicationDelegate MyEvent;
}
```

Publisher registration:
```csharp
public static async Task Run()
{
    DefaultWampChannelFactory factory = new DefaultWampChannelFactory();

    IWampChannel channel =
        factory.CreateJsonChannel("ws://localhost:8080/ws", "realm1");

    await channel.Open();

    IDisposable publisherDisposable = 
        channel.RealmProxy.Services.RegisterPublisher(new MyPublisher());

    // call publisherDisposable.Dispose(); to unsubscribe from the event.
}
```

>Note: if the delegate used is of any Action&lt;&gt; type, the publication will send the parameters as the positional arguments of the publication, otherwise it will use the parameters as the keyword arguments of the publication (with the delegate parameters' names as the keys).

>Note:  The samples are based on [this](https://github.com/tavendo/AutobahnPython/tree/master/examples/twisted/wamp/basic/pubsub/complex) AutobahnJS sample, but are a bit different (WampSharp doesn't support publishing both positional arguments and keyword arguments with this feature)