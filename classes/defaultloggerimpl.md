[ithit.webdav.server](../wiki) > [DefaultLoggerImpl](defaultloggerimpl)

# Class: DefaultLoggerImpl

Default logger implementation.

## Hierarchy

**DefaultLoggerImpl**

## Implements

* [ILogger](ilogger)

## Index

### Constructors

* [constructor](defaultloggerimpl#constructor)

### Properties

* [IsDebugEnabled](defaultloggerimpl#isdebugenabled)
* [LogFlags](defaultloggerimpl#logflags)

### Accessors

* [FileSize](defaultloggerimpl#filesize)
* [LogFile](defaultloggerimpl#logfile)
* [MaxBackups](defaultloggerimpl#maxbackups)

### Methods

* [LogDebug](defaultloggerimpl#logdebug)
* [LogError](defaultloggerimpl#logerror)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DefaultLoggerImpl**(): [DefaultLoggerImpl](defaultloggerimpl)

*Defined in [Logger/DefaultLoggerImpl.ts:24](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L24)*

Initializes new instance.

**Returns:** [DefaultLoggerImpl](defaultloggerimpl)

___

## Properties

<a id="isdebugenabled"></a>

###  IsDebugEnabled

**● IsDebugEnabled**: *`boolean`* = false

*Implementation of [ILogger](ilogger).[IsDebugEnabled](ilogger#isdebugenabled)*

*Defined in [Logger/DefaultLoggerImpl.ts:17](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L17)*

Determines whether debug mode is enabled.

___
<a id="logflags"></a>

###  LogFlags

**● LogFlags**: *[LogFlagsEnum](logflagsenum)*

*Implementation of [ILogger](ilogger).[LogFlags](ilogger#logflags)*

*Defined in [Logger/DefaultLoggerImpl.ts:24](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L24)*

Logging flags.
*__remarks__*: By default Engine does not log GET response body and PUT request body.

___

## Accessors

<a id="filesize"></a>

###  FileSize

getFileSize(): `number`setFileSize(value: *`number`*): `void`

*Defined in [Logger/DefaultLoggerImpl.ts:67](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L67)*

Gets and sets maximum log file size in bytes.
*__value__*: Maximum log file size in bytes. Default is 1048576 bytes.

*__remarks__*: When the file exceeds the size specified by FileSize the new log file is created. The old file is renamed to <filename>.<number>.

**Returns:** `number`

*Defined in [Logger/DefaultLoggerImpl.ts:70](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L70)*

Gets and sets maximum log file size in bytes.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="logfile"></a>

###  LogFile

getLogFile(): `string`setLogFile(value: *`string`*): `void`

*Defined in [Logger/DefaultLoggerImpl.ts:55](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L55)*

Log file path.

**Returns:** `string`

*Defined in [Logger/DefaultLoggerImpl.ts:58](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L58)*

Log file path.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="maxbackups"></a>

###  MaxBackups

getMaxBackups(): `number`setMaxBackups(value: *`number`*): `void`

*Defined in [Logger/DefaultLoggerImpl.ts:79](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L79)*

Gets and sets Maximum number of log file backups.
*__value__*: Amount of log file backups. Default is 1.

*__remarks__*: If the amount of the backup files created is higher than MaxBackups the oldest file is automatically deleted.

**Returns:** `number`

*Defined in [Logger/DefaultLoggerImpl.ts:82](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L82)*

Gets and sets Maximum number of log file backups.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___

## Methods

<a id="logdebug"></a>

###  LogDebug

▸ **LogDebug**(message: *`string`*): `void`

*Implementation of [ILogger](ilogger).[LogDebug](ilogger#logdebug)*

*Defined in [Logger/DefaultLoggerImpl.ts:37](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L37)*

Logs in debug mode.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message. |

**Returns:** `void`

___
<a id="logerror"></a>

###  LogError

▸ **LogError**(message: *`string`*, exception: *`Exception`*): `void`

*Implementation of [ILogger](ilogger).[LogError](ilogger#logerror)*

*Defined in [Logger/DefaultLoggerImpl.ts:48](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Logger/DefaultLoggerImpl.ts#L48)*

Logs message in error mode.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| exception | `Exception` |  Exception to be logged. |

**Returns:** `void`

___

