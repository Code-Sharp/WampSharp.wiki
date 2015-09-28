**Contents**

1. [New features](#new-features)
    * [Router side authentication](#router-side-authentication)
    * [WampChannelFactory fluent syntax](#wampchannelfactory-fluent-syntax)
    * [RawSocket rewrite](#rawsocket-rewrite)
    * [Meta-api descriptor service](#meta-api-descriptor-service)
2. [Internal changes](#internal-changes)
	* [Bug fixes](#bug-fixes)

### New features

####Router side authentication

From this version, [[router-side authentication|Router side authentication]] is supported. In particular [[WAMP-CRA is supported|WAMP CRA router side authentication]].

Also, [[Cookie based authenticators are supported|Cookie based router side authentication]].

Currently authentication details (authid, authmethod and authrole) are forwarded to callees if the caller is disclosed. These are accessible via WampInvocationContext. This might change according to the [WAMP spec decision](https://github.com/wamp-proto/wamp-proto/issues/57).

####WampChannelFactory fluent syntax

This version introduces new api to obtain a IWampChannel. The api is fluent and allows customization.

In order to use it, you need to add an using directive. Note that the available api depends on which WampSharp packages you installed. (For instance, if you haven't installed WampSharp.NewtonsoftMsgpack, then msgpack extensions method won't be present)

```csharp
using WampSharp.V2.Fluent;
```


Examples:

```csharp
IWampChannelFactory factory = new WampChannelFactory();

IWampChannel channel =
    factory.ConnectToRealm("realm1")
           .WebSocketTransport("ws://127.0.0.1:8080/ws")
           .MsgpackSerialization()
           .Build();

await channel.Open();
```

This feels more modular in some sense:

```csharp
IWampChannelFactory factory = new WampChannelFactory();

IWampChannel channel =
    factory.ConnectToRealm("realm1")
           .WebSocketTransport("ws://127.0.0.1:8080/ws")
           .JsonSerialization(new JsonSerializer
           {
               ContractResolver = new CamelCasePropertyNamesContractResolver()
           })
           .CraAuthentication(authenticationId: "peter", secret: "secret1")
           .Build();

await channel.Open();
```

The actual reason this api is introduced is for RawSocket channels, see RawSocket section.

####RawSocket rewrite

This version includes a total rewrite of [RawSocket transport](https://github.com/wamp-proto/wamp-proto/blob/master/spec/advanced/rawsocket-transport.md). The current rewrite implements the [revised RawSocket transport spec](https://github.com/tavendo/AutobahnPython/issues/291) and is implemented using the framework's TcpListener class, instead of [SuperSocket](https://github.com/kerryjiang/SuperSocket).

In order to use the router-side RawSocket transport, install the WampSharp.RawSocket package. Then create a WampHost (or an WampAuthenticationHost) and register the RawSocketTransport. Example:
```csharp
IWampHost host = new WampHost();

RawSocketTransport transport =
    new RawSocketTransport(TcpListener.Create(8080));

host.RegisterTransport(transport,
                       new JTokenJsonBinding());

```


#####RawSocket client transport

The RawSocket rewrite, made it easier to use the same codebase in order to implement a RawSocket client transport. In order to obtain a RawSocket IWampChannel, you can use the fluent syntax api:

```csharp
IWampChannel channel =
    factory.ConnectToRealm("realm1")
           .RawSocketTransport("127.0.0.1", 8080)
           .MsgpackSerialization()
           .Build();

```
This fluent-api allows some RawSocket customization features:
```csharp
IWampChannel channel =
    factory.ConnectToRealm("realm1")
           .RawSocketTransport("127.0.0.1", 8080)
           .ConnectFrom(new IPEndPoint(IPAddress.Loopback, 1345))
           // Chooses the port to connect from
           .AutoPing(TimeSpan.FromSeconds(45))
           // Enables auto-ping
           .MsgpackSerialization()
           .Build();
```

> Note: currently [crossbar](crossbar.io) and Autobahn variants [don't implement RawSocket's ping/pongs](https://github.com/crossbario/crossbar/issues/381). Therefore, auto-ping is disabled by default. You can enable it manually, both for router-side transport (by passing to the RawSocketTransport constructor an non-null auto-ping interval) and for client-side transport (as in the sample).

####Meta-api descriptor service

### Bug fixes

####Meta-api descriptor service

> Written with [StackEdit](https://stackedit.io/).
