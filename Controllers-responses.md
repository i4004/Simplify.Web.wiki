All default controllers responses can be found in `Simplify.Web.Responses` namespace.

### StaticTpl

Loads specified template and puts it to the data collector (template data will be added to the `MainContent` variable of the `DataCollector`).

* StaticTpl(string templateFileName) - just loads and puts template data to the `DataCollector`.

```csharp
public override ControllerResponse Invoke()
{
	return new StaticTpl("Default");
}
```

* StaticTpl(string templateFileName, string title) - the same as above, but also adds a site title into the `Title` variable of `DataCollector`.

```csharp
public override ControllerResponse Invoke()
{
	return new StaticTpl("MyPageTemplate", StringTable.MyPageTitle);
}
```

### Tpl

Puts a string into the `MainContent` variable of the `DataCollector`.

```csharp
public override ControllerResponse Invoke()
{
	return new Tpl("Some text");
}
```

```csharp
public override ControllerResponse Invoke()
{
	return new Tpl("Some text", StringTable.MyPageTitle);
}
```

```csharp
public override ControllerResponse Invoke()
{
	return new Tpl(TemplateFactory.Load("MyPageTemplate").Get(), StringTable.MyPageTitle);
}
```

### Ajax

Sends a string to a client and HTML page will not be generated.

```csharp
public override ControllerResponse Invoke()
{
	return new Ajax("Some string");
}
```

### InlineTpl

The same as `Tpl`, but at first parameter you can specify exact `DataCollector` variable name.

```csharp
public override ControllerResponse Invoke()
{
	return new InlineTpl("LoginControl", TemplateFactory.Load("LoginControlTemplate").Get());
}
```

### Redirect

Redirects the client to an URL or by specifying a redirection type.

```csharp
public override ControllerResponse Invoke()
{
	return new Redirect("http://somelink.com");
}
```

```csharp
public override ControllerResponse Invoke()
{
	return new Redirect(RedirectionType.PreviousPage);
}
```

### File

Sends a file to the client

```csharp
public override ControllerResponse Invoke()
{
	return new File("MyFile.txt", "text/plain", Encoding.UTF8.GetBytes("My file content"));
}
```

### ViewModel<T>

Serializes a view model and puts it into a template, then that template will be put into the `MainContent` variable of the `DataCollector`.

```csharp
public class LoginViewModel
{
	[Required]
	public string UserName { get; set; }

	[Required]
	public string Password { get; set; }

	public bool RememberMe { get; set; }
}

public override ControllerResponse Invoke()
{
	var model = new LoginViewModel {UserName = "Foo"};
	return new ViewModel<LoginViewModel>("LoginPage", model);
}

```

[<< Previous page](https://github.com/i4004/Simplify.Web/wiki/Controllers-routing) [Next page >>](https://github.com/i4004/Simplify.Web/wiki/Controllers-properties)
