[ithit.webdav.server](../README.md) > [ILogger](../interfaces/ilogger.md)

# Interface: ILogger

Engine uses this interface to perform logging.

## Hierarchy

**ILogger**

## Implemented by

* [DefaultLoggerImpl](../classes/defaultloggerimpl.md)

## Index

### Properties

* [IsDebugEnabled](ilogger.md#isdebugenabled)
* [LogFlags](ilogger.md#logflags)

### Methods

* [LogDebug](ilogger.md#logdebug)
* [LogError](ilogger.md#logerror)

---

## Properties

<a id="isdebugenabled"></a>

###  IsDebugEnabled

**● IsDebugEnabled**: *`boolean`*

*Defined in ILogger.ts:29*

Determines whether debug mode is enabled.

___
<a id="logflags"></a>

###  LogFlags

**● LogFlags**: *[LogFlagsEnum](../enums/logflagsenum.md)*

*Defined in ILogger.ts:35*

Logging flags.
*__remarks__*: By default Engine does not log GET response body and PUT request body.

___

## Methods

<a id="logdebug"></a>

###  LogDebug

▸ **LogDebug**(message: *`string`*): `void`

*Defined in ILogger.ts:17*

Logs message in debug mode.

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |

**Returns:** `void`

___
<a id="logerror"></a>

###  LogError

▸ **LogError**(message: *`string`*, exception: *`Exception`*): `void`

*Defined in ILogger.ts:24*

Logs message in error mode.

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| exception | `Exception` |

**Returns:** `void`

___

