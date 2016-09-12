##### Simplify.Web uses [MVC pattern](https://en.wikipedia.org/wiki/Model-view-controller), so it has:
* Controllers (which processes HTTP request);
* Views (which generates page contents (not needed for small pages, because [StaticTpl](https://github.com/i4004/Simplify.Web/blob/master/src/Simplify.Web/Responses/StaticTpl.cs) controller response or [Tpl](https://github.com/i4004/Simplify.Web/blob/master/src/Simplify.Web/Responses/Tpl.cs) controller response can be used));
* Model - your entity classes.

##### It uses [MVVM pattern](https://en.wikipedia.org/wiki/Model_View_ViewModel):
* Controllers can get view model from HTTP request using `Controller<T>` And `AsyncController<T>` controllers base classes and `Model` property in them;
* Can set view model to HTTP response by [ITemplate.Model](https://github.com/i4004/Simplify/blob/master/src/Simplify.Templates/TemplateModelExtensions.cs) extension method.

### Simplify.Web pipeline

1. Simplify.Web receives incoming HTTP request;
2. Creates instances of controllers (which can handle current request) via IOC container;
3. Executes controllers instances;
4. Processes controllers responses;
5. Builds page:
 * Loads `Master.tpl` template;
 * Inserts data from `DataCollector` class to it;
 * Sets Simplify.Web  variables;
6. Sends generated page to client.


* If controller returns `Redirect` response or `Ajax` response then the 5 and 6 step will be skipped;
* If current request is a request for static file and it is available for process (exists), then it will be processed by static files request handler (or by IIS, if it is hosted in Katana) and the 2 step and above will be skipped.

[<< Previous page](https://github.com/i4004/Simplify.Web/wiki/Getting-started) [Next page >>](https://github.com/i4004/Simplify.Web/wiki/Controllers-basics)
