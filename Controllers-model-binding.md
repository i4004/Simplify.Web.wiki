View model can be serialized from HTTP GET request query string or POST data and then used in controller:

To do this, you should use `Controller<T>` or `AsyncController<T>` base classes for your controller, and  then specify a model type in type parameter `T`.

### Example

View model class:
```csharp
public class LoginViewModel
{
	[Required]
	public string UserName { get; set; }

	[Required]
	public string Password { get; set; }

	public bool RememberMe { get; set; }
}
```

Controller:
```csharp
public class LoginController : Controller<LoginViewModel>
{
	public override ControllerResponse Invoke()
	{
		// Accessing serialized model
		if (Model.Password == ... && Model.UserName == ...)
		{
			...
		}

		...
	}
}
```

Form:
```html
<form method="post">
	<input type="text" name="UserName" />
	<input type="Password" name="Password" />
	<input type="checkbox" name="RememberMe"/> Remember me
	<button type="submit">Login</button>
</form>
```

*Note, what model serialization and validation will be executed only on `Model` property first access.*

By default view model will be serialized from HTTP GET query string or standard HTTP POST form data (depending on current request method).
For JSON type of data you can use [JSON serializer](https://github.com/i4004/AcspNet/wiki/AcspNet.Json).

### Properties types

Supported view model properties types by default: `string`, `bool`, `bool?`, `int`, `int?`, `decimal`, `decimal?`, `DateTime`, `DateTime?`.

For `DateTime` serialization you can use `DateTimeFormat` attribute.
By this attribute you can specify `DateTime` source data format, for example: `[DateTimeFormat("dd.MM.yyyy Hh:mm")]`

### Properties validation

All validation attributes can be found in `AcspNet.ModelBinding.Attributes` namespace;

Available properties validation attributes by default:

* `[Required]` - indicates what field is required field (can be set for any supported field types);
* `[MaxLength(5)]` - specifying string property maximum length;
* `[MinLength(2)]` - specifying string property minimum length;
* `[EMailAttribute(2)]` - string property should be a valid e-mail address;
* `[Regex(^[a-zA-Z]+$)]` - string property should match specified regular expression;

[Full example](https://github.com/i4004/AcspNet/blob/master/src/Examples/AcspNet.Examples.SelfHosted)

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Controllers-properties) [Next page >>](https://github.com/i4004/AcspNet/wiki/Views-basics)
