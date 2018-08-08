[ithit.webdav.server](../README.md) > [FileLogger](../classes/filelogger.md)

# Class: FileLogger

Provides static methods for writing to a log file.
*__remarks__*: By default the log file is not created if you did not specify log file name. You can specify the folder and file name setting @see LogFile property. Amount of output and maximum file size are controlled via @see Level and @see FileSize properties.

*__remarks__*: Important! If you host your server in IIS/ASP.NET make sure your log file is created outside of the \\bin folder. If your logfile will be created in a \\bin folder, your server will restart each time the logfile is updated, recycling application and session state.

## Hierarchy

**FileLogger**

## Index

### Accessors

* [FileSize](filelogger.md#filesize)
* [Level](filelogger.md#level)
* [LogFile](filelogger.md#logfile)
* [MaxBackups](filelogger.md#maxbackups)

### Methods

* [WriteMessage](filelogger.md#writemessage)

---

## Accessors

<a id="filesize"></a>

### `<Static>` FileSize

getFileSize(): `number`setFileSize(value: *`number`*): `void`

*Defined in Logger/FileLogger.ts:72*

Gets and sets maximum log file size in bytes.
*__value__*: Maximum log file size in bytes. Default is 1048576 bytes.

*__remarks__*: When the file exceeds the size specified by FileSize the new log file is created. The old file is renamed to <filename>.<number>.

**Returns:** `number`

*Defined in Logger/FileLogger.ts:75*

Gets and sets maximum log file size in bytes.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="level"></a>

### `<Static>` Level

getLevel(): [LogLevel](../enums/loglevel.md)setLevel(value: *[LogLevel](../enums/loglevel.md)*): `void`

*Defined in Logger/FileLogger.ts:60*

Gets and sets how much information is written to log file.
*__value__*: Logging level. Default is Info

*__remarks__*: Provides the method of limiting amount of logging output. During the development you will usually set @c LogLevel to @see LogLevel.All or @see LogLevel.Debug level, while deploying you can set it to @see LogLevel.Error or @see LogLevel.Fatal .

**Returns:** [LogLevel](../enums/loglevel.md)

*Defined in Logger/FileLogger.ts:63*

Gets and sets how much information is written to log file.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [LogLevel](../enums/loglevel.md) |

**Returns:** `void`

___
<a id="logfile"></a>

### `<Static>` LogFile

getLogFile(): `string`setLogFile(value: *`string`*): `void`

*Defined in Logger/FileLogger.ts:46*

Gets and sets log file name and path.
*__value__*: Log file name and path.

*__remarks__*: By default the log file is created in the folder where the calling assembly resides. The folder in which you plan store your log files must exist and your web application must have enough permission for writing and creating files in this folder. Note that if you are creating HttpHandler-based server usually on Windows XP your web application runs under ASPNET account while on Windows 2003 it runs under Network Service account.

*__remarks__*: If you are requesting your server with a WebDAV client and log file is not created, most likely there is no permissions for creating file or the web requests simply does not reach your application.

```
public class WebDAVHandler : IHttpHandler
{
  public void ProcessRequest(HttpContext context)
  {
    FileLogger.LogFile = context.Request.PhysicalApplicationPath + "WebDAVlog.txt";
    ...
  }
  ...
}
```

**Returns:** `string`

*Defined in Logger/FileLogger.ts:49*

Gets and sets log file name and path.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="maxbackups"></a>

### `<Static>` MaxBackups

getMaxBackups(): `number`setMaxBackups(value: *`number`*): `void`

*Defined in Logger/FileLogger.ts:84*

Gets and sets Maximum number of log file backups.
*__value__*: Amount of log file backups. Default is 1.

*__remarks__*: If the amount of the backup files created is higher than MaxBackups the oldest file is automatically deleted.

**Returns:** `number`

*Defined in Logger/FileLogger.ts:87*

Gets and sets Maximum number of log file backups.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___

## Methods

<a id="writemessage"></a>

### `<Static>` WriteMessage

▸ **WriteMessage**(message: *`string`*, level?: *[LogLevel](../enums/loglevel.md)*): `void`

*Defined in Logger/FileLogger.ts:104*

Wrights a message to a log file with a specified log level.
*__example__*: ```
FileLogger.LogFile = "C:\WebDAV\WebDAVServerLog.txt"; // C:\WebDAV\ must exist and the application must have enough permission to write and create files in this folder
FileLogger.Level = LogLevel.Warn;
FileLogger.WriteMessage("My error message", LogLevel.Error); // this message will be written to the log file
FileLogger.WriteMessage("My debug message", LogLevel.Debug); // this message will not be written to the log file
FileLogger.WriteMessage("My info message"); // this message will not be written to the log file
```

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| message | `string` | - |
| `Default value` level | [LogLevel](../enums/loglevel.md) |  LogLevel.Info |

**Returns:** `void`

___

