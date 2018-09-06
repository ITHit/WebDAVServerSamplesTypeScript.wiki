[ithit.webdav.server](../wiki) > [L:](l_) > [IMethodHandler](l_.imethodhandler)

# Interface: IMethodHandler

Represents HTTP method handler.
*__desc__*: The IT Hit WebDAV Server Engine allows creating custom HTTP handlers and replacing original engine handlers. To add or replace handler call [DavEngine.RegisterMethodHandler](l_.davengine#registermethodhandler) method passing HTTP method name and object instance implementing. The original handler, if any, is returned from [DavEngine.RegisterMethodHandler](l_.davengine#registermethodhandler) method.

*__desc__*: The [IMethodHandler.ProcessRequest](l_.imethodhandler#processrequest) method of this interface is called by the engine during [DavEngine.Run](l_.davengine#run) call. The hierarchy item returned from [DavContextBase.GetHierarchyItem](l_.davcontextbase#gethierarchyitem) is passed to ProcessRequest method as a parameter.

*__remarks__*: The handler must call [DavContextBase.BeforeResponse](l_.davcontextbase#beforeresponse) when all update methods have been called and the handler is about to start writing response.

## Hierarchy

**IMethodHandler**

## Implemented by

* [BaseDavHandler](l_.basedavhandler)
* [PropfindDavHandler](l_.propfinddavhandler)

## Index

### Properties

* [EnableInputDebugLogging](l_.imethodhandler#enableinputdebuglogging)
* [EnableOutputBuffering](l_.imethodhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](l_.imethodhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](l_.imethodhandler#appliesto)
* [ProcessRequest](l_.imethodhandler#processrequest)

---

## Properties

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

**● EnableInputDebugLogging**: *`boolean`*

*Defined in Extensibility/IMethodHandler.ts:60*

Determines whether input read by this handler shall be logged if debug logging is enabled.
*__returns__*: Boolean indicating whether input shall be logged in debug mode.

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

**● EnableOutputBuffering**: *`boolean`*

*Defined in Extensibility/IMethodHandler.ts:48*

Determines whether engine can buffer content to calculate content length.
*__returns__*: Boolean indicating whether content shall be buffered to calculated content length. Engine will look at this property only if [DavEngine.CalculateContentLength](l_.davengine#calculatecontentlength) is true.

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

**● EnableOutputDebugLogging**: *`boolean`*

*Defined in Extensibility/IMethodHandler.ts:54*

Determines whether output produces by this handler shall be logged if debug logging is enabled.
*__returns__*: Boolean indicating whether output shall be logged in debug mode.

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `boolean`

*Defined in Extensibility/IMethodHandler.ts:41*

Determines whether this method shall be enlisted in 'supported-method-set' for item .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Hierarchy item returned from [DavContextBase.GetHierarchyItem](l_.davcontextbase#gethierarchyitem) or null. |

**Returns:** `boolean`
indicating whether this handler implementation can handle request for the item.

___
<a id="processrequest"></a>

###  ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*): `void`

*Defined in Extensibility/IMethodHandler.ts:34*

Enables processing of HTTP Web requests by a custom handler.
*__remarks__*: The [IMethodHandler.ProcessRequest](l_.imethodhandler#processrequest) method is called by the engine during [DavEngine.Run](l_.davengine#run) call. The hierarchy item returned from [DavContextBase.GetHierarchyItem](l_.davcontextbase#gethierarchyitem) is passed to this method. If [DavContextBase.GetHierarchyItem](l_.davcontextbase#gethierarchyitem) returns null the null is passed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |  Instance of your context class derived from [DavContextBase](l_.davcontextbase) class. |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Hierarchy item returned from [DavContextBase.GetHierarchyItem](l_.davcontextbase#gethierarchyitem) or null. |

**Returns:** `void`

___

