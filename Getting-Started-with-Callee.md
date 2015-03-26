_**Note**: WampSharp WAMP v2 support is still in development, not stable yet_

_**Note**: You need [NuGet](http://www.nuget.org) for this tutorial_

#### Before you start

See [[Getting started with WAMPv2]] and create a WampChannel/WampHost your calleee will be registered to.


### About Callee role

WAMPv2 defines a Callee role, that is a role that can register a remote procedure call to the router (using the REGISTER/UNREGISTER messages). The callee's procedure can be invoked by the router (using the INVOCATION message). The callee can response with a result or an error to the router  (using the YIELD/ERROR message).

WampSharp supports two methods for consuming the callee role.

#### Reflection based callee

The Reflection based callee is the easiest way to register callee methods to a WAMP router.

In order to use it, create a class having methods decorated with [WampProcedure] attribute.
Then create an instance of the class and register it using the RegisterCalee method of the Services property  
of the IWampRealm/IWampRealmProxy instance.

##### Router sample

```csharp
using System;
using WampSharp.V2;
using WampSharp.V2.Realm;
using WampSharp.V2.Rpc;

namespace MyNamespace
{
    public interface IArgumentsService
    {
        [WampProcedure("com.arguments.ping")]
        void Ping();

        [WampProcedure("com.arguments.add2")]
        int Add2(int a, int b);

        [WampProcedure("com.arguments.stars")]
        string Stars(string nick = "somebody", int stars = 0);
    }

    public class ArgumentsService : IArgumentsService
    {
        public void Ping()
        {
        }

        public int Add2(int a, int b)
        {
            return a + b;
        }

        public string Stars(string nick = "somebody", int stars = 0)
        {
            return string.Format("{0} starred {1}x", nick, stars);
        }
    }

    internal class Program
    {
        public static void Main(string[] args)
        {
            const string location = "ws://127.0.0.1:8080/";

            using (IWampHost host = new DefaultWampHost(location))
            {
                IArgumentsService instance = new ArgumentsService();

                IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");

                Task<IAsyncDisposable> registrationTask = realm.Services.RegisterCallee(instance);
                // await registrationTask;
                registrationTask.Wait();

                host.Open();

                Console.WriteLine("Server is running on " + location);
                Console.ReadLine();
            }
        }
    }
}
```

##### Client sample
 
```csharp
using System;
using System.Threading.Tasks;
using WampSharp.V2;
using WampSharp.V2.Client;
using WampSharp.V2.Rpc;

namespace MyNamespace
{
    public interface IArgumentsService
    {
        [WampProcedure("com.arguments.ping")]
        void Ping();

        [WampProcedure("com.arguments.add2")]
        int Add2(int a, int b);

        [WampProcedure("com.arguments.stars")]
        string Stars(string nick = "somebody", int stars = 0);
    }

    public class ArgumentsService : IArgumentsService
    {
        public void Ping()
        {
        }

        public int Add2(int a, int b)
        {
            return a + b;
        }

        public string Stars(string nick = "somebody", int stars = 0)
        {
            return string.Format("{0} starred {1}x", nick, stars);
        }
    }

    internal class Program
    {
        public static void Main(string[] args)
        {
            const string location = "ws://127.0.0.1:8080/";

            DefaultWampChannelFactory channelFactory = new DefaultWampChannelFactory();

            IWampChannel channel = channelFactory.CreateJsonChannel(location, "realm1");

            Task openTask = channel.Open();

            // await openTask;
            openTask.Wait();

            IArgumentsService instance = new ArgumentsService();

            IWampRealmProxy realm = channel.RealmProxy;

            Task<IAsyncDisposable> registrationTask = realm.Services.RegisterCallee(instance);
            // await registrationTask;
            registrationTask.Wait();

            Console.ReadLine();
        }
    }
}
```

#### Raw callee

Although reflection based callee is the simplest method to register callee procedures, it is limited to C# features.

WampSharp provides a lower level api that allows to deal with rpc operations as they're sent/received, which is called Raw callee.

Actually, the reflection based callee api is built above the Raw callee api.

In order to use the raw callee api, create a class that implements the IWampRpcOperation interface, and register it using Register method of RpcOperationCatalog property of IWampRealm/IWampRealmProxy interfaces.

In order to make it easier to implement this interface, two base classes are provided, named SyncLocalRpcOperation and AsyncLocalRpcOperation.

##### Router sample

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using WampSharp.Core.Serialization;
using WampSharp.V2;
using WampSharp.V2.Client;
using WampSharp.V2.Realm;
using WampSharp.V2.Rpc;

namespace MyNamespace
{
    public class ArgLenOperation : SyncLocalRpcOperation
    {
        private readonly RpcParameter[] mParameters = new RpcParameter[0];

        public ArgLenOperation()
            : base("com.arguments.arglen")
        {
        }

        protected override object InvokeSync<TMessage>(IWampRawRpcOperationRouterCallback caller,
                                                       IWampFormatter<TMessage> formatter,
                                                       InvocationDetails details,
                                                       TMessage[] arguments,
                                                       IDictionary<string, TMessage> argumentsKeywords,
                                                       out IDictionary<string, object> outputs)
        {
            outputs = null;

            int argumentsLength = 0;

            if (arguments != null)
            {
                argumentsLength = arguments.Length;
            }

            int argumentKeyWordsLength = 0;

            if (argumentsKeywords != null)
            {
                argumentKeyWordsLength = argumentsKeywords.Count;
            }

            return new int[] { argumentsLength, argumentKeyWordsLength };
        }

        public override RpcParameter[] Parameters
        {
            get { return mParameters; }
        }

        public override bool HasResult
        {
            get { return true; }
        }

        public override CollectionResultTreatment CollectionResultTreatment
        {
            get
            {
                return CollectionResultTreatment.Multivalued;
            }
        }
    }

    internal class Program
    {
        public static void Main(string[] args)
        {
            const string location = "ws://127.0.0.1:8080/";

            using (IWampHost host = new DefaultWampHost(location))
            {
                ArgLenOperation operation = new ArgLenOperation();

                IWampHostedRealm realm = host.RealmContainer.GetRealmByName("realm1");

                realm.RpcCatalog.Register(operation);

                host.Open();

                Console.WriteLine("Server is running on " + location);
                Console.ReadLine();
            }
        }
    }
}
```

##### Client sample
 
```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using WampSharp.Core.Serialization;
using WampSharp.V2;
using WampSharp.V2.Client;
using WampSharp.V2.Core.Contracts;
using WampSharp.V2.Rpc;

namespace MyNamespace
{
    public class ArgLenOperation : SyncLocalRpcOperation
    {
        private readonly RpcParameter[] mParameters = new RpcParameter[0];

        public ArgLenOperation()
            : base("com.arguments.arglen")
        {
        }

        protected override object InvokeSync<TMessage>(IWampRawRpcOperationRouterCallback caller,
                                                       IWampFormatter<TMessage> formatter,
                                                       InvocationDetails details,
                                                       TMessage[] arguments,
                                                       IDictionary<string, TMessage> argumentsKeywords,
                                                       out IDictionary<string, object> outputs)
        {
            outputs = null;

            int argumentsLength = 0;

            if (arguments != null)
            {
                argumentsLength = arguments.Length;
            }

            int argumentKeyWordsLength = 0;

            if (argumentsKeywords != null)
            {
                argumentKeyWordsLength = argumentsKeywords.Count;
            }

            return new int[] { argumentsLength, argumentKeyWordsLength };
        }

        public override RpcParameter[] Parameters
        {
            get { return mParameters; }
        }

        public override bool HasResult
        {
            get { return true; }
        }

        public override CollectionResultTreatment CollectionResultTreatment
        {
            get { return CollectionResultTreatment.Multivalued; }
        }
    }

    internal class Program
    {
        public static void Main(string[] args)
        {
            const string location = "ws://127.0.0.1:8080/";

            DefaultWampChannelFactory channelFactory = new DefaultWampChannelFactory();

            IWampChannel channel = channelFactory.CreateJsonChannel(location, "realm1");

            Task openTask = channel.Open();

            // await openTask;
            openTask.Wait();

            ArgLenOperation operation = new ArgLenOperation();

            IWampRealmProxy realm = channel.RealmProxy;

            RegisterOptions registerOptions = new RegisterOptions();

            Task<IAsyncDisposable> registrationTask = realm.RpcCatalog.Register(operation, registerOptions);
            // await registrationTask;
            registrationTask.Wait();

            Console.ReadLine();
        }
    }
}
```

#### See also

* [[Callee role]] for more information about WampSharp callee implementation.