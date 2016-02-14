Each AcspNet framework class is replaceable, you can create your implementation of any class and use it instead of, to do that, you should create a class in your web-site assembly derived from `BaseAcspNetBootstrapper` and the use provided methods to register your implementation.

### Basic types registration

Some AcspNet classes by default registered using general register method of IOC container without custom creation. For that classes your can just simply set type.

#### For example, if you want to use your custom page processor

First you create your class which you want to use:

```csharp
public class MyPageProcessor : IPageProcessor
{
	private readonly PageProcessor _pp;

	public MyPageProcessor(IPageBuilder pageBuilder, IResponseWriter responseWriter, IRedirector redirector)
	{
		_pp = new PageProcessor(pageBuilder, responseWriter, redirector);
	}

	public Task ProcessPage(IDIContainerProvider containerProvider, IOwinContext context)
	{
		// some custom code

		return _pp.ProcessPage(containerProvider, context);
	}
}
```

#### Then, create your custom bootstrapper and set page processor type in constructor

```csharp
public class MyBootstrapper : BaseAcspNetBootstrapper
{
	public MyBootstrapper()
	{
		// Setting type of your page processor
		SetPageProcessorType<MyPageProcessor>();
	}
}
```

**`MyBootstrapper` class will be loaded by framework automatically when framework starts.**

### Types with complex constructor registration

Some AcspNet types only creating by register delegate of IOC container, for example, `StaticFilesRequestHandler`:

```csharp
public virtual void RegisterStaticFilesRequestHandler()
{
	DIContainer.Current.Register<IStaticFilesRequestHandler>(
		p =>
			new StaticFilesRequestHandler(p.Resolve<IAcspNetSettings>().StaticFilesPaths,
				p.Resolve<IEnvironment>().SitePhysicalPath, p.Resolve<IResponseWriter>()), LifetimeType.PerLifetimeScope);
}
```

For such king of classes you should override respective Register method (you can do the same for basic AcspNet types).

#### Example

Your custom `StaticFilesRequestHandler`:

```csharp
public class MyStaticFilesRequestHandler : IStaticFilesRequestHandler
{
	public MyStaticFilesRequestHandler(IList<string> staticFilesPaths, string sitePhysicalPath, IResponseWriter responseWriter)
	{
	}

	public bool IsStaticFileRoutePath(IOwinContext context)
	{
		// Some logic
	}

	public Task ProcessRequest(IOwinContext context)
	{
		// Some logic
	}
}
```

#### Registration override

```csharp
public class MyBootstrapper : BaseAcspNetBootstrapper
{
	public override void RegisterStaticFilesRequestHandler()
	{
		DIContainer.Current.Register<IStaticFilesRequestHandler>(
			p =>
				new MyStaticFilesRequestHandler(p.Resolve<IAcspNetSettings>().StaticFilesPaths,
					p.Resolve<IEnvironment>().SitePhysicalPath, p.Resolve<IResponseWriter>()), LifetimeType.PerLifetimeScope);
	}
}
```

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Dependency-Injection) [Next page >>](https://github.com/i4004/AcspNet/wiki/Custom-controller-response)
