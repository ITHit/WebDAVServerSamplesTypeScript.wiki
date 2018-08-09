[ithit.webdav.server](../wiki) > [ILogger](ilogger)

# Interface: ILogger

Engine uses this interface to perform logging.

## Hierarchy

**ILogger**

## Implemented by

* [DefaultLoggerImpl](defaultloggerimpl)

## Index

### Properties

* [IsDebugEnabled](ilogger#isdebugenabled)
* [LogFlags](ilogger#logflags)

### Methods

* [LogDebug](ilogger#logdebug)
* [LogError](ilogger#logerror)

---

## Properties

<a id="isdebugenabled"></a>

###  IsDebugEnabled

**● IsDebugEnabled**: *`boolean`*

*Defined in [ILogger.ts:29](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/ILogger.ts#L29)*

Determines whether debug mode is enabled.

___
<a id="logflags"></a>

###  LogFlags

**● LogFlags**: *[LogFlagsEnum](logflagsenum)*

*Defined in [ILogger.ts:35](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/ILogger.ts#L35)*

Logging flags.
*__remarks__*: By default Engine does not log GET response body and PUT request body.

___

## Methods

<a id="logdebug"></a>

###  LogDebug

▸ **LogDebug**(message: *`string`*): `void`

*Defined in [ILogger.ts:17](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/ILogger.ts#L17)*

Logs message in debug mode.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |

**Returns:** `void`

___
<a id="logerror"></a>

###  LogError

▸ **LogError**(message: *`string`*, exception: *`Exception`*): `void`

*Defined in [ILogger.ts:24](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/ILogger.ts#L24)*

Logs message in error mode.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| exception | `Exception` |  Exception to be logged. |

**Returns:** `void`

___

