[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [ILogger](ITHit.WebDAV.Server.ILogger)

# Interface: ILogger

Engine uses this interface to perform logging.

#####

## Hierarchy

**ILogger**

## Index

### Properties

* [isDebugEnabled](ITHit.WebDAV.Server.ILogger#isdebugenabled)
* [logFlags](ITHit.WebDAV.Server.ILogger#logflags)

### Methods

* [logDebug](ITHit.WebDAV.Server.ILogger#logdebug)
* [logError](ITHit.WebDAV.Server.ILogger#logerror)

---

## Properties

<a id="isdebugenabled"></a>

###  isDebugEnabled

**● isDebugEnabled**: *`boolean`*

*Defined in ILogger.d.ts:20*

Determines whether debug mode is enabled.

#####

___
<a id="logflags"></a>

###  logFlags

**● logFlags**: *[LogFlagsEnum](ITHit.WebDAV.Server.LogFlagsEnum)*

*Defined in ILogger.d.ts:26*

Logging flags.

#####
*__remarks__*:   
By default Engine does not log GET response body and PUT request body.

___

## Methods

<a id="logdebug"></a>

###  logDebug

▸ **logDebug**(message: *`string`*): `void`

*Defined in ILogger.d.ts:33*

Logs message in debug mode.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |

**Returns:** `void`

___
<a id="logerror"></a>

###  logError

▸ **logError**(message: *`string`*, exception: *`Exception`*): `void`

*Defined in ILogger.d.ts:41*

Logs message in error mode.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| exception | `Exception` |  Exception to be logged. |

**Returns:** `void`

___

