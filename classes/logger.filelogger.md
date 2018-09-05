[ithit.webdav.server](../wiki) > [Logger](logger) > [FileLogger](logger.filelogger)

# Class: FileLogger

Provides static methods for writing to a log file.
*__remarks__*: By default the log file is not created if you did not specify log file name. You can specify the folder and file name setting [LogFile](logger.filelogger#logfile) property. Amount of output and maximum file size are controlled via [Level](logger.filelogger#level) and [FileSize](logger.filelogger#filesize) properties.

*__remarks__*: Important! If you host your server in IIS/ASP.NET make sure your log file is created outside of the \\bin folder. If your logfile will be created in a \\bin folder, your server will restart each time the logfile is updated, recycling application and session state.

## Hierarchy

**FileLogger**

## Index

### Accessors

* [FileSize](logger.filelogger#filesize)
* [Level](logger.filelogger#level)
* [LogFile](logger.filelogger#logfile)
* [MaxBackups](logger.filelogger#maxbackups)

### Methods

* [WriteMessage](logger.filelogger#writemessage)

---

## Accessors

<a id="filesize"></a>

### `<Static>` FileSize

getFileSize(): `number`setFileSize(value: *`number`*): `void`

*Defined in Logger.module/FileLogger.ts:61*

Gets and sets maximum log file size in bytes.
*__value__*: Maximum log file size in bytes. Default is 1048576 bytes.

*__remarks__*: When the file exceeds the size specified by FileSize the new log file is created. The old file is renamed to <filename>.<number>.

**Returns:** `number`

*Defined in Logger.module/FileLogger.ts:64*

Gets and sets maximum log file size in bytes.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="level"></a>

### `<Static>` Level

getLevel(): [LogLevel](logger.loglevel)setLevel(value: *[LogLevel](logger.loglevel)*): `void`

*Defined in Logger.module/FileLogger.ts:49*

Gets and sets how much information is written to log file.
*__value__*: Logging level. Default is Info

*__remarks__*: Provides the method of limiting amount of logging output. During the development you will usually set @c LogLevel to [LogLevel.All](logger.loglevel#all) or [LogLevel.Debug](logger.loglevel#debug) level, while deploying you can set it to [LogLevel.Error](logger.loglevel#error) or [LogLevel.Fatal](logger.loglevel#fatal) .

**Returns:** [LogLevel](logger.loglevel)

*Defined in Logger.module/FileLogger.ts:52*

Gets and sets how much information is written to log file.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [LogLevel](logger.loglevel) |

**Returns:** `void`

___
<a id="logfile"></a>

### `<Static>` LogFile

getLogFile(): `string`setLogFile(value: *`string`*): `void`

*Defined in Logger.module/FileLogger.ts:35*

Gets and sets log file name and path.
*__value__*: Log file name and path.

*__remarks__*: By default the log file is created in the folder where the calling assembly resides. The folder in which you plan store your log files must exist and your web application must have enough permission for writing and creating files in this folder. Note that if you are creating HttpHandler-based server usually on Windows XP your web application runs under ASPNET account while on Windows 2003 it runs under Network Service account.

*__remarks__*: If you are requesting your server with a WebDAV client and log file is not created, most likely there is no permissions for creating file or the web requests simply does not reach your application.

**Returns:** `string`

*Defined in Logger.module/FileLogger.ts:38*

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

*Defined in Logger.module/FileLogger.ts:73*

Gets and sets Maximum number of log file backups.
*__value__*: Amount of log file backups. Default is 1.

*__remarks__*: If the amount of the backup files created is higher than MaxBackups the oldest file is automatically deleted.

**Returns:** `number`

*Defined in Logger.module/FileLogger.ts:76*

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

▸ **WriteMessage**(message: *`string`*, level?: *[LogLevel](logger.loglevel)*): `void`

*Defined in Logger.module/FileLogger.ts:85*

Wrights a message to a log file with a specified log level.

**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| message | `string` | - |  Message to be logged. |
| `Default value` level | [LogLevel](logger.loglevel) |  LogLevel.Info |  Logging level. |

**Returns:** `void`

___

