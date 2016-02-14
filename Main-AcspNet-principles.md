AcspNet uses [MVC pattern](https://en.wikipedia.org/wiki/Model-view-controller), so it has controllers which processes HTTP request, views which generates page contents (not needed for very small pages, because [StaticTpl](https://github.com/i4004/AcspNet/blob/master/src/AcspNet/Responses/StaticTpl.cs) controller response or [Tpl](https://github.com/i4004/AcspNet/blob/master/src%2FAcspNet%2FResponses%2FTpl.cs) controller response can be used etc.) and model - your entity classes.

It also uses similarity of [MVVM pattern](https://en.wikipedia.org/wiki/Model_View_ViewModel), so controllers can get view model from request via using `Controller<T>` And `AsyncController<T>` classes and Model property.
And can send view model by [ITemplate.Model](https://github.com/i4004/Simplify/blob/master/src/Simplify.Templates/TemplateModelExtensions.cs) extension method to template.

### AcspNet pipeline

1. AcspNet receives incoming HTTP request;
2. Creates controllers instances via IOC container which can handle current request;
3. Executes controllers instances;
4. Processes controllers responses;
5. Builds page: loads `Master.tpl` template, inserts data from `DataCollector` class to it, sets AcspNet variables;
6. Sends generated page to client.

If controller returns Redirect response of Ajax response etc. then the 5, 6 step will be skipped.

If current request is a request for static file and it is available for process, then the 2 step and above will be skipped.

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Getting-started) [Next page >>](https://github.com/i4004/AcspNet/wiki/Controllers-basics)
