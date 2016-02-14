`AcspNet.Owin.Security.AesDataProtectorProvider` - is a AES cryptic provider for OWIN autnetication middlewares.

Available at NuGet as [binary package](https://www.nuget.org/packages/AcspNet.Owin.Security.AesDataProtectorProvider/)

### Registration

```csharp
public class Startup
{
	public void Configuration(IAppBuilder app)
	{
		...
		app.UseAesDataProtectorProvider();

		app.UseAcspNet();
	}
}
```

### Usage example with cookie authentication


```csharp
public class Startup
{
	public void Configuration(IAppBuilder app)
	{
		app.UseCookieAuthentication(new CookieAuthenticationOptions
		{
			AuthenticationType = DefaultAuthenticationTypes.ApplicationCookie,
			LoginPath = new PathString("/login")
		});

		app.UseAesDataProtectorProvider();

		app.UseAcspNet();
	}
}
```
