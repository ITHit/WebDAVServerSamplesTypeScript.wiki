[ithit.webdav.server](Home) > [ILogger](ITHit.WebDAV.Server.ILogger)

# Interface: ILogger


Engine uses this interface to perform logging.

## Hierarchy

**ILogger**

## Implemented by

* [DefaultLoggerImpl](ITHit.WebDAV.Server.Logger.DefaultLoggerImpl)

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

*Defined in ILogger.ts:15*


Determines whether debug mode is enabled.


___
<a id="logflags"></a>

###  logFlags

**● logFlags**: *[LogFlagsEnum](ITHit.WebDAV.Server.LogFlagsEnum)*

*Defined in ILogger.ts:21*


Logging flags.



 *__remarks__*: 

By default Engine does not log GET response body and PUT request body.
 



___

## Methods

<a id="logdebug"></a>

###  logDebug

▸ **logDebug**(message: *`string`*): `void`

*Defined in ILogger.ts:26*


Logs message in debug mode.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |

**Returns:** `void`

___
<a id="logerror"></a>

###  logError

▸ **logError**(message: *`string`*, exception?: *[Error](ITHit.WebDAV.Server.DavException#error)*): `void`

*Defined in ILogger.ts:33*


Logs message in error mode.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  Message to be logged. |
| `Optional` exception | [Error](ITHit.WebDAV.Server.DavException#error) |  Exception to be logged. |

**Returns:** `void`

___

