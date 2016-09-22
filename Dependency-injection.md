Dependency injection is used by default using [Simplify.DI](https://github.com/i4004/Simplify/wiki/Simplify.DI) IOC container for all classes in Simplify.Web including user's controllers and views.

* Controllers and views registers automatically in IOC container when framework starts;
* If your controllers or views uses constructor injection, then you should register that dependencies before `app.UseSimplify.Web();` call.

Please refer to [Simplify.DI](https://github.com/i4004/Simplify/wiki/Simplify.DI) for registration details.

[<< Previous page](https://github.com/i4004/Simplify.Web/wiki/Lists-generator) [Next page >>](https://github.com/i4004/Simplify.Web/wiki/Custom-Simplify.Web-bootstrapper)
