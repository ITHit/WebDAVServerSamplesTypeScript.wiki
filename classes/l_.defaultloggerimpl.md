[ithit.webdav.server](../wiki) > [L:](l_) > [DefaultLoggerImpl](l_.defaultloggerimpl)

# Class: DefaultLoggerImpl

Default logger implementation.

## Hierarchy

**DefaultLoggerImpl**

## Implements

* [ILogger](l_.ilogger)

## Index

### Constructors

* [constructor](l_.defaultloggerimpl#constructor)

### Properties

* [IsDebugEnabled](l_.defaultloggerimpl#isdebugenabled)
* [LogFlags](l_.defaultloggerimpl#logflags)

### Accessors

* [FileSize](l_.defaultloggerimpl#filesize)
* [LogFile](l_.defaultloggerimpl#logfile)
* [MaxBackups](l_.defaultloggerimpl#maxbackups)

### Methods

* [LogDebug](l_.defaultloggerimpl#logdebug)
* [LogError](l_.defaultloggerimpl#logerror)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DefaultLoggerImpl**(): [DefaultLoggerImpl](l_.defaultloggerimpl)

*Defined in Logger/DefaultLoggerImpl.ts:24*

Initializes new instance.

**Returns:** [DefaultLoggerImpl](l_.defaultloggerimpl)

___

## Properties

<a id="isdebugenabled"></a>

###  IsDebugEnabled

**● IsDebugEnabled**: *`boolean`* = false

*Implementation of [ILogger](l_.ilogger).[IsDebugEnabled](l_.ilogger#isdebugenabled)*

*Defined in Logger/DefaultLoggerImpl.ts:17*

Determines whether debug mode is enabled.

___
<a id="logflags"></a>

###  LogFlags

**● LogFlags**: *[LogFlagsEnum](l_.logflagsenum)*

*Implementation of [ILogger](l_.ilogger).[LogFlags](l_.ilogger#logflags)*

*Defined in Logger/DefaultLoggerImpl.ts:24*

Logging flags.
*__remarks__*: By default Engine does not log GET response body and PUT request body.

___

## Accessors

<a id="filesize"></a>

###  FileSize

getFileSize(): `number`setFileSize(value: *`number`*): `void`

*Defined in Logger/DefaultLoggerImpl.ts:67*

Gets and sets maximum log file size in bytes.
*__value__*: Maximum log file size in bytes. Default is 1048576 bytes.

*__remarks__*: When the file exceeds the size specified by FileSize the new log file is created. The old file is renamed to <filename>.<number>.

**Returns:** `number`

*Defined in Logger/DefaultLoggerImpl.ts:70*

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

*Defined in Logger/DefaultLoggerImpl.ts:55*

Log file path.

**Returns:** `string`

*Defined in Logger/DefaultLoggerImpl.ts:58*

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

*Defined in Logger/DefaultLoggerImpl.ts:79*

Gets and sets Maximum number of log file backups.
*__value__*: Amount of log file backups. Default is 1.

*__remarks__*: If the amount of the backup files created is higher than MaxBackups the oldest file is automatically deleted.

**Returns:** `number`

*Defined in Logger/DefaultLoggerImpl.ts:82*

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

*Implementation of [ILogger](l_.ilogger).[LogDebug](l_.ilogger#logdebug)*

*Defined in Logger/DefaultLoggerImpl.ts:37*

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

*Defined in Logger/DefaultLoggerImpl.ts:48*

Logs message in error mode.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| exception | `Exception` |  Exception to be logged. |

**Returns:** `void`

___

