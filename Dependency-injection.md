Dependency injection is used by default using [Simplify.DI](https://github.com/i4004/Simplify/wiki/Simplify.DI) IOC container for all classes in AcspNet including controllers and views.
Controllers and views registers automatically in IOC container when framework starts.

If your controllers or views uses constructor injection, then you should register that dependencies in `Program.cs` or `Startup.cs` file, before `app.UseAcspNet();` call.

Please refer to [Simplify.DI](https://github.com/i4004/Simplify/wiki/Simplify.DI) for registration details.

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Lists-generator) [Next page >>](https://github.com/i4004/AcspNet/wiki/Custom-AcspNet-bootstrapper)
