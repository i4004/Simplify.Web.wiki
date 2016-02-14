`FileReader` is a class for loading localizable text files from specifed in [AcspNet configuration](https://github.com/i4004/AcspNet/wiki/AcspNet-configuration) data folder.

File name should contain language prefix.

For example, if you loading file `Menu.xml`, then it should be named `Menu.{language}.xml` in data folder.

File will be loaded for current language, if current language file does not exist, then the file for default language will be loaded.

##### Example:

```csharp
public class MyController : Controller
{
	public override ControllerResponse Invoke()
	{
		// It loads Menu.en.xml file
		var myData = FileReader.LoadXDocument("Menu.xml");
		...
	}
}
```

##### If you are loading XML files via LoadXDocument then you can specify file name without extension:

```csharp
public class MyController : Controller
{
	public override ControllerResponse Invoke()
	{
		// It loads Menu.en.xml file
		var myData = FileReader.LoadXDocument("Menu");
		...
	}
}
```

##### And just some text files can be loaded (for example, HTML file):

```csharp
public class MyController : Controller
{
	public override ControllerResponse Invoke()
	{
		// It loads Menu.en.xml file
		var myData = FileReader.LoadTextDocument("SomeFile.html");
		...
	}
}
```

[<< Previous page](https://github.com/i4004/AcspNet/wiki/String-table) [Next page >>](https://github.com/i4004/AcspNet/wiki/AcspNet-context)
