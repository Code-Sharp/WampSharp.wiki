_**Note**: WampSharp WAMP v2 support is still in development, not stable yet_

_**Note**: You need [NuGet](http://www.nuget.org) for this tutorial_

Create a new Console Application in Visual Studio.

Add WampSharp MyGet feed to packages sources:
Go to Tools -> Options -> Package Manager -> Pacakges Sources
Click on the **+** button and add a NuGet feed. Enter in its Name "WampSharp preview feed" and in ins Source "https://www.myget.org/F/wampsharp/".

Create a new Console Application.
Install WampSharp: 

Go to Tools -> NuGet Package Manager -> Package Manager Console. 
Choose in the Package Manager Console in the Package Source "WampSharp preview feed".
Enter in the Package Manager Console
<code>
Install-Package WampSharp.Default -Pre
</code>

Now WampSharp is installed on your project.
See the following tutorials for getting started:

* [[Getting Started with Router]]
* [[Getting Started with Callee]]
* [[Getting Started with Callee]]
* [[Getting Started with Subscriber]]
* [[Getting Started with Publisher]]

[[Category:WAMPv2]]