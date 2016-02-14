To use custom model view binder you should register it using `HttpModelHandler.RegisterModelBinder`, it will be added to binders pipeline.

```csharp
public class Startup
{
	public void Configuration(IAppBuilder app)
	{
		...

		HttpModelHandler.RegisterModelBinder<MyModelBinder>();

		app.UseAcspNet();
	}
}
```

Binder should be deriver from `IModelBinder` interface.

```csharp
public class MyModelBinder : IModelBinder
{
	public void Bind<T>(ModelBinderEventArgs<T> args)
	{
		// deserialization logic
	}
}
```

If you just want to use your binder without default binders, then you should clear binders list first.

```csharp
public class Startup
{
	public void Configuration(IAppBuilder app)
	{
		...
		HttpModelHandler.ModelBindersTypes.Clear();
		HttpModelHandler.RegisterModelBinder<MyModelBinder>();

		app.UseAcspNet();
	}
}
```

One example of custom model binder is [JsonModelBinder](https://github.com/i4004/AcspNet/blob/master/src/Extensions/AcspNet.Json/ModelBinding/Binders/JsonModelBinder.cs).

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Authentication) [Next page >>](https://github.com/i4004/AcspNet/wiki/Custom-view-model-validators)
