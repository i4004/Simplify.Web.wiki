# Getting Started

To create your first Simplify.Web application you can first install the templates package from nuget.org:

```console
dotnet new -i Simplify.Web.Templates
```

| Template | Short Name |
| :------ | :------ |
| Angular template | sweb.angular |
| Api template | sweb.api |
| Minimal template | sweb.minimal |
| Windows service hosted api template | sweb.api.windowsservice |

Use the short name to create a project based on selected template:

```console
dotnet new sweb.angular -n HelloWorldApplication
```

Then just run it(it will download required nuget and npm packages at first build).

## Examples

You can find some examples [here](https://github.com/i4004/Simplify.Web/tree/master/src/SampleApps)

[Next page >>](https://github.com/i4004/Simplify.Web/wiki/Main-Simplify.Web-principles)
