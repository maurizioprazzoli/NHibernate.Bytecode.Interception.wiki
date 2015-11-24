This is an implementation of Lightweight BytecodeProvider adding interceptor functionalities.

NHibernate provides a great way to construct proxy object that support Lazy initialization (both lazy collections and lazy properties).

The aim of this project is to provide support for inject custom behaviors into activated object, an example could be AOP programming.

I've tried many ByteCode provider but I've found problem because:
* some of them are lack of some funzionality such as lazy collection or lazy properties
* implementation is coupled to a specific container such as Unity or Castle ...

This BytecodeProvider is capable to intercept following event:

* NHibernate need to activate some object Type (Example: Model.Item), we can activate this object thorough container and inject it into NHibernate

* NHibernate have created some Proxy object (Example: ItemProxy), we can register this object into container and inject some custom behaviors

* NHibernate need to activate Proxy Object Example (Example ItemProxy), we can resolve this object from container and provide custom behaviors (we can also register and resolve this Proxy object is it's not present into contaner in order to inject some custom behaviors)

Example of usage:

`NHibernate.Cfg.Environment.BytecodeProvider = new NHibernate.Bytecode.Interception.Lightweight.BytecodeProviderImpl(new CustomBytecodeProviderInterceptor());`

It's possible to trap event through this sample interceptor class:

`class CustomBytecodeProviderInterceptor : EmptyBytecodeProviderInterceptor`
`{`
    `public override object CreateInstance(System.Type type)`
    `{`
        `return null;`
    `}`

    `public override object CreateInstance(System.Type type, bool nonPublic)`
    `{`
        `return null;`
    `}`

    `public override object CreateInstance(System.Type type, object[] ctorArgs)`
    `{`
        `return null;`
    `}`

    `public override object CreateProxyInstance(System.Type proxyType)`
    `{`
        `return null;`
    `}`

    `public override object CreateProxyInstance(System.Type proxyType, object[] args)`
    `{`
        `return null;`
    `}`

    `public override void ProxyTypeCreated(System.Type proxyType)`
    `{`

    `}`
`}`