You can use variables provided by the framework in any HTML templates:

* `{SV:SiteUrl}` - site url

Example: will be `http://mysite.org` if current page link is `http://mysite.org/add/user`

* `{~}` - site virtual path

Example: will be `/mysite` if current page link is `http://somedomain.org/mysite/add/user`
will be empty if current page link is `http://somedomain.org/add/user`

* `{SV:TemplatesDir}` - templates location

Example: will be `Templates` if `Environment.TemplatesPath` is `Templates`

* `{SV:Style}` - templates location

Example: will be `Main` if `Environment.SiteStyle` is `Main`

* `{SV:Language}` - current request language

Example: will be `en` if `LanguageManager.Language` is `en`

* `{SV:LanguageExt}` - current request language with dot

Example: will be `.en` if `LanguageManager.Language` is `en`

[<< Previous page](https://github.com/i4004/AcspNet/wiki/AcspNet-configuration) [Next page >>](https://github.com/i4004/AcspNet/wiki/Static-content)
