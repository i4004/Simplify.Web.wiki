`AcspNet.Json` is a package which provides JSON controller response for controllers and JSON view model binder.

Available at NuGet as [binary package](https://www.nuget.org/packages/AcspNet.Json/)

### Using JSON controller response

Framework execution will be stopped and object will be parsed to JSON string and sent to client
```csharp
	public class MyController : Controller
	{
		public override ControllerResponse Invoke()
		{
			return new Json(myObj);
		}
	}
```

### Using JSON view model binder

Registering binder:
```csharp
public void Configuration(IAppBuilder app)
{
	...
	HttpModelHandler.RegisterModelBinder<JsonModelBinder>();

	app.UseAcspNet();
}
```
