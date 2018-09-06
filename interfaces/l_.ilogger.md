[ithit.webdav.server](../wiki) > [L:](l_) > [ILogger](l_.ilogger)

# Interface: ILogger

Engine uses this interface to perform logging.

## Hierarchy

**ILogger**

## Implemented by

* [DefaultLoggerImpl](l_.defaultloggerimpl)

## Index

### Properties

* [IsDebugEnabled](l_.ilogger#isdebugenabled)
* [LogFlags](l_.ilogger#logflags)

### Methods

* [LogDebug](l_.ilogger#logdebug)
* [LogError](l_.ilogger#logerror)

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

**● LogFlags**: *[LogFlagsEnum](l_.logflagsenum)*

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

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |

**Returns:** `void`

___
<a id="logerror"></a>

###  LogError

▸ **LogError**(message: *`string`*, exception?: *[Exception](l_.itemexceptionresponse#exception)*): `void`

*Defined in ILogger.ts:24*

Logs message in error mode.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| `Optional` exception | [Exception](l_.itemexceptionresponse#exception) |  Exception to be logged. |

**Returns:** `void`

___

