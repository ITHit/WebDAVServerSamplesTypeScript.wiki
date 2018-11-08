[ithit.webdav.server](Home) > [Logger](ITHit.WebDAV.Server.Logger) > [DefaultLoggerImpl](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl)

# Class: DefaultLoggerImpl


Default logger implementation.

## Hierarchy

**DefaultLoggerImpl**

## Implements

* [ILogger](ITHit.WebDAV.Server.ILogger)

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#constructor)

### Properties

* [isDebugEnabled](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#isdebugenabled)
* [logFlags](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#logflags)

### Accessors

* [fileSize](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#filesize)
* [logFile](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#logfile)
* [maxBackups](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#maxbackups)

### Methods

* [logDebug](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#logdebug)
* [logError](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl#logerror)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DefaultLoggerImpl**(): [DefaultLoggerImpl](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl)

*Defined in Logger/DefaultLoggerImpl.ts:23*


Initializes new instance.


**Returns:** [DefaultLoggerImpl](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl)

___

## Properties

<a id="isdebugenabled"></a>

###  isDebugEnabled

**● isDebugEnabled**: *`boolean`* = false

*Implementation of [ILogger](ITHit.WebDAV.Server.ILogger).[isDebugEnabled](ITHit.WebDAV.Server.ILogger#isdebugenabled)*

*Defined in Logger/DefaultLoggerImpl.ts:16*


Determines whether debug mode is enabled.


___
<a id="logflags"></a>

###  logFlags

**● logFlags**: *[LogFlagsEnum](ITHit.WebDAV.Server.LogFlagsEnum)*

*Implementation of [ILogger](ITHit.WebDAV.Server.ILogger).[logFlags](ITHit.WebDAV.Server.ILogger#logflags)*

*Defined in Logger/DefaultLoggerImpl.ts:23*


Logging flags.



 *__remarks__*: 

By default Engine does not log GET response body and PUT request body.
 



___

## Accessors

<a id="filesize"></a>

###  fileSize

getfileSize(): `number`setfileSize(value: *`number`*): `void`

*Defined in Logger/DefaultLoggerImpl.ts:67*


Gets and sets maximum log file size in bytes.


 
 *__value__*: Maximum log file size in bytes. Default is 1048576 bytes.
 



 *__remarks__*: 

When the file exceeds the size specified by FileSize the new log file is created. The old file is renamed to <filename>.<number>.
 



**Returns:** `number`

*Defined in Logger/DefaultLoggerImpl.ts:70*


Gets and sets maximum log file size in bytes.


**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="logfile"></a>

###  logFile

getlogFile(): `string`setlogFile(value: *`string`*): `void`

*Defined in Logger/DefaultLoggerImpl.ts:54*


Log file path.


**Returns:** `string`

*Defined in Logger/DefaultLoggerImpl.ts:57*


Log file path.


**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="maxbackups"></a>

###  maxBackups

getmaxBackups(): `number`setmaxBackups(value: *`number`*): `void`

*Defined in Logger/DefaultLoggerImpl.ts:79*


Gets and sets Maximum number of log file backups.


 
 *__value__*: Amount of log file backups. Default is 1.
 



 *__remarks__*: 

If the amount of the backup files created is higher than MaxBackups the oldest file is automatically deleted.
 



**Returns:** `number`

*Defined in Logger/DefaultLoggerImpl.ts:82*


Gets and sets Maximum number of log file backups.


**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___

## Methods

<a id="logdebug"></a>

###  logDebug

▸ **logDebug**(message: *`string`*): `void`

*Implementation of [ILogger](ITHit.WebDAV.Server.ILogger).[logDebug](ITHit.WebDAV.Server.ILogger#logdebug)*

*Defined in Logger/DefaultLoggerImpl.ts:36*


Logs in debug mode.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message. |

**Returns:** `void`

___
<a id="logerror"></a>

###  logError

▸ **logError**(message: *`string`*, exception?: *[Error](ITHit.WebDAV.Server.DavException#error)*): `void`

*Implementation of [ILogger](ITHit.WebDAV.Server.ILogger).[logError](ITHit.WebDAV.Server.ILogger#logerror)*

*Defined in Logger/DefaultLoggerImpl.ts:47*


Logs message in error mode.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| `Optional` exception | [Error](ITHit.WebDAV.Server.DavException#error) |  Exception to be logged. |

**Returns:** `void`

___

