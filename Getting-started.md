To create your first Simplify.Web application you can install the [VS 2017 Pacckage (latest Simplify.Web)](https://marketplace.visualstudio.com/vsgallery/65202090-fe7b-409c-b33d-cc307da87297) or [VS 2013-2015 Package (Simplify.Web 1.1)](https://visualstudiogallery.msdn.microsoft.com/e5283471-281b-4485-bb7f-ebde9224b373) from the visual studio online gallery,
and then just use the respective project templates:

![New project window](https://github.com/i4004/Simplify.Web/wiki/images/getting-started-1.png)

Then just compile (it will download required nuget packages at first build) and run it.

### Example of Katana application:

New project structure:

![New project structure](https://github.com/i4004/Simplify.Web/wiki/images/getting-started-2.png)

Start debugging and after launch you will see "Hello world!" in default web-site page:

![New project structure](https://github.com/i4004/Simplify.Web/wiki/images/getting-started-3.png)

### Typical Simplify.Web application consist of:
* `Startup.cs` file - startup file for your application, here your should initialize [OWIN](http://owin.org/) components. Simplify.Web is also an owin middleware;

```csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
       app.UseSimplifyWeb();
    }
}
```

* `App_Data` folder - storage point for file-based data stores (for example string table files);
* `App_Data/StringTable.en.xml` - string table default file, contains string table localizable items;

```xml
﻿<?xml version="1.0" encoding="utf-8" ?>

<items>
    <item name="SiteTitle" value="WebApplication5" />
    <item name="HtmlListDefaultItemLabel" value="Not selected..." />
</items>
```
SiteTitle - default and prefix site title, used by framework

HtmlListDefaultItemLabel - lists generator control default item, used by ListsGenerator class

* `Templates` - folder for storing HTML template files, should contain atleast `Master.tpl` file;
* `Templates/Master.tpl` file - web-site master template file, typically contains base layout for web-site (html, header, body tags);
* `Controllers` folder - folder for placing your controller classes (can  be any folder);
* `Views` folder - folder for placing your views classes (can  be any folder);

### Defaults

* by default "styles", "scripts", "images", "content" and "fonts" folders is opened for read access. Static files (css, js, images etc.) should be placed here

### Examples
You can find example Simplify.Web application which is using controllers, views, templates, localization, js/css frameworks, authentication and so on [here](https://github.com/i4004/Simplify.Web/tree/master/src/Examples/Simplify.Web.Examples.SelfHosted)

[Next page >>](https://github.com/i4004/Simplify.Web/wiki/Main-Simplify.Web-principles)
