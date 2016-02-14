To create your first AcspNet application you can install [AcspNet project templates package](http://visualstudiogallery.msdn.microsoft.com/25a4534d-5a5b-4cce-aecf-523c3679a1c3) from visual studio online gallery,
and then just use respective project templates:

![New project window](https://github.com/i4004/AcspNet/wiki/Images/GettingStarted1.png)

Then just compile (it will download required nuget packages at first build) and run it.

### Example of Katana application:

New project structure:

![New project structure](https://github.com/i4004/AcspNet/wiki/Images/GettingStarted2.png)

Start debugging and after launch you will see "Hello world!" in default web-site page:

![New project structure](https://github.com/i4004/AcspNet/wiki/Images/GettingStarted3.png)

### Typical AcspNet application consist of:
* `Startup.cs` file - startup file for your application, here your should initialize [OWIN](http://owin.org/) components. AcspNet is also an owin middleware;

```csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
       app.UseAcspNet();
    }
}
```

* `App_Data` folder - storage point for file-based data stores (for example string table files);
* `App_Data/StringTable.en.xml` - string table default file, contains string table localizable items;

```xml
﻿<?xml version="1.0" encoding="utf-8" ?>

<items>
    <item name="SiteTitle" value="WebApplication5" />
    <item name="FormTitleMessageBox" value="Information" />
    <item name="HtmlListDefaultItemLabel" value="Not selected..." />
</items>
```
SiteTitle - default and prefix site title, used by framework

FormTitleMessageBox - message box control title, used by MessageBox class

HtmlListDefaultItemLabel - lists generator control default item, used by ListsGenerator class

* `Templates` - folder for storing HTML template files, should contain atleast `Master.tpl` file;
* `Templates/Master.tpl` file - web-site master template file, typically contains base layout for web-site (html, header, body tags);
* `Controllers` folder - folder for placing your controller classes (can  be any folder);
* `Views` folder - folder for placing your views classes (can  be any folder);
* `Templates/AcspNet/MessageBox` folder for MessageBox class templates, this templates is used to generate error, informational or Ok message boxed.

### Defaults

* by default "Styles", "Scripts", "Images", "Content" and "fonts" folders is opened for read access. Static files (css, js, images etc.) should be placed here

### Examples
You can find example AcspNet application which is using controllers, views, templates, localization, js/css frameworks, authentication and so on [here](https://github.com/i4004/AcspNet/tree/master/src/Examples/AcspNet.Examples.SelfHosted)

[Next page >>](https://github.com/i4004/AcspNet/wiki/Main-AcspNet-principles)
