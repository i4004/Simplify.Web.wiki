With `AcspNetContext` class you can access raw Microsoft OWIN context classes and current some current request data:

* `SiteUrl` - current site URL, for example: `http://mysite.com` or `http://localhost/mysite/`;
* `VirtualPath` - current site virtual path, for example: `/mysite`, if current site is places in virtual directory: `http://localhost/mysite/`;
* `Context` - full `IOwinContext` context;
* `Request` - `IOwinRequest`;
* `Response` - `IOwinResponse`;
* `Query` - `IReadableStringCollection` which contains current request parsed query string;
* `Form` - `IFormCollection` which contains current request parsed HTTP POST form data;
* `IsAjax` - property which indicates what current request is AJAX request;

[<< Previous page](https://github.com/i4004/AcspNet/wiki/File-reader) [Next page >>](https://github.com/i4004/AcspNet/wiki/Environment)
