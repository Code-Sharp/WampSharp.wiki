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

Currently authentication details (authid, authmethod and authrole) are forwarded to callees if the caller is disclosed. This might change according to the WAMP spec decision.

####WampChannelFactory fluent syntax

####RawSocket rewrite

####Meta-api descriptor service

### Bug fixes

####Meta-api descriptor service

> Written with [StackEdit](https://stackedit.io/).
