`TemplateFactory` is a class for loading HTML templates.

You can load templates by `Load("template name")` or `LoadAsync("template name")` methods.
Templates are loading from specified templates folder in [AcspNet configuration](https://github.com/i4004/AcspNet/wiki/AcspNet-configuration) or from current assembly (this option also can be enabled in [AcspNet configuration](https://github.com/i4004/AcspNet/wiki/AcspNet-configuration)).

Templates can be cached in memory (this option also can be enabled in [AcspNet configuration](https://github.com/i4004/AcspNet/wiki/AcspNet-configuration)).

**For just static pages it is recommended to use respective `StaticTpl` controller response** instead of `TemplateFactory`.

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Static-content) [Next page >>](https://github.com/i4004/AcspNet/wiki/Data-collector)
