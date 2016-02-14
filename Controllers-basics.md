AcspNet have 4 types of controllers base classes:

* `Controller` - general controller, processes HTTP request;
* `AsyncController` - the same as `Controller` class, but can process request asynchronously (can contain await operations and return Task);
* `Controller<T>` - the same as `Controller` class, but can get view model from request. `T` - is a type of view model. View model can be accessed via this controller `T Model` property. View model will be parsed from request only on `T Model` first access;
* `AsyncController<T>` - the same as `Controller<T>` but can process request asynchronously.

Each user created controller must be derived from one of this controller classes and contain `Invoke` method.
This method will be called on request process.
Each controller must return instance of some class derived from [ControllerResponse](https://github.com/i4004/AcspNet/blob/master/src/AcspNet/ControllerResponse.cs) type or null.
Classes derived from `ControllerResponse` can do some actions, for example, to put template data to [DataCollector](https://github.com/i4004/AcspNet/blob/master/src/AcspNet/Modules/DataCollector.cs) (main class for page HTML data collection) or to redirect client to another page.

[Here](https://github.com/i4004/AcspNet/wiki/Controllers-responses) is the list, description and examples of available controller responses.

##### Example of controller which loads `Navbar.tpl` template file and puts it to `DataCollector` `Navbar` variable.

```csharp
public class NavbarController :Controller
{
	public override ControllerResponse Invoke()
	{
		return new InlineTpl("Navbar", TemplateFactory.Load("Navbar"));
	}
}
```

If controller does not have any attributes, then it will run on each HTTP reqest.

To set controller for handling only specific action and request type you can use controller attributes from [AcspNet.Attributes](https://github.com/i4004/AcspNet/tree/master/src/AcspNet/Attributes) namespace.

##### Example of controller which loads `About.tpl` template file and puts it to `DataCollector` `MainContent` variable.

this controller runs only on HTTP GET request with `about` action like: `http://mysite.com/about`

```csharp
[Get("about")]
public class AboutController : Controller
{
	public override ControllerResponse Invoke()
	{
		return new StaticTpl("Static/About");
	}
}
```

[Here](https://github.com/i4004/AcspNet/wiki/Controller-attributes) is the list, description and examples of available controller attributes.

### Async controllers

Async controllers must return `Task<ControllerResponse>` instead of just `ControllerResponse`

```csharp
public class NavbarController : AsyncController
{
	public async override Task<ControllerResponse> Invoke()
	{
		return new InlineTpl("Navbar", await TemplateFactory.LoadAsync("Navbar"));
	}
}
```

Then, after calling `await TemplateFactory.LoadAsync("Navbar")` method execution will be passed to another controller which also can handle current request, and them will be executed in paraller.
At the end of execution of all controllers for current request, controller responses will be processed for each async controller (sync controllers responses is processed immediately after `Invoke` method finished its execution).

### Accessing a views

To access a view from controller you should use `GetView<T>()` method.

```csharp
public class MyController : Controller
{
	public override ControllerResponse Invoke()
	{
		var view = GetView<LoginView>();
		...
	}
}
```

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Main-AcspNet-principles) [Next page >>](https://github.com/i4004/AcspNet/wiki/Controllers-attributes)
