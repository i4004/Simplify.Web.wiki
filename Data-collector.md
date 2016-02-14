`DataCollector` is a class what combines all HTML page data together.

All user controllers should put HTML data to it, then, when page build starts, the master template wil be loaded and data from `DataCollector` will be inserted to it and sent to client.

**It is recommended to use respective `Tpl`, `StaticTpl` controller responses** instead of `DataCollector` directly.

[<< Previous page](https://github.com/i4004/AcspNet/wiki/Template-factory) [Next page >>](https://github.com/i4004/AcspNet/wiki/String-table)
