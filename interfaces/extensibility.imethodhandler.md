[ithit.webdav.server](../wiki) > [Extensibility](extensibility) > [IMethodHandler](extensibility.imethodhandler)

# Interface: IMethodHandler

Represents HTTP method handler.
*__desc__*: The IT Hit WebDAV Server Engine allows creating custom HTTP handlers and replacing original engine handlers. To add or replace handler call [DavEngine.RegisterMethodHandler](davengine#registermethodhandler) method passing HTTP method name and object instance implementing. The original handler, if any, is returned from [DavEngine.RegisterMethodHandler](davengine#registermethodhandler) method.

*__desc__*: The [IMethodHandler.ProcessRequest](extensibility.imethodhandler#processrequest) method of this interface is called by the engine during [DavEngine.Run](davengine#run) call. The hierarchy item returned from [DavContextBase.GetHierarchyItem](davcontextbase#gethierarchyitem) is passed to ProcessRequest method as a parameter.

*__remarks__*: The handler must call [DavContextBase.BeforeResponse](davcontextbase#beforeresponse) when all update methods have been called and the handler is about to start writing response.

## Hierarchy

**IMethodHandler**

## Implemented by

* [BaseDavHandler](impl.basedavhandler)
* [MyCustomGetHandler](mycustomgethandler)
* [PropfindDavHandler](impl.propfinddavhandler)

## Index

### Properties

* [EnableInputDebugLogging](extensibility.imethodhandler#enableinputdebuglogging)
* [EnableOutputBuffering](extensibility.imethodhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](extensibility.imethodhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](extensibility.imethodhandler#appliesto)
* [ProcessRequest](extensibility.imethodhandler#processrequest)

---

## Properties

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

**● EnableInputDebugLogging**: *`boolean`*

*Defined in Extensibility.module/IMethodHandler.ts:60*

Determines whether input read by this handler shall be logged if debug logging is enabled.
*__returns__*: Boolean indicating whether input shall be logged in debug mode.

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

**● EnableOutputBuffering**: *`boolean`*

*Defined in Extensibility.module/IMethodHandler.ts:48*

Determines whether engine can buffer content to calculate content length.
*__returns__*: Boolean indicating whether content shall be buffered to calculated content length. Engine will look at this property only if [DavEngine.CalculateContentLength](davengine#calculatecontentlength) is true.

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

**● EnableOutputDebugLogging**: *`boolean`*

*Defined in Extensibility.module/IMethodHandler.ts:54*

Determines whether output produces by this handler shall be logged if debug logging is enabled.
*__returns__*: Boolean indicating whether output shall be logged in debug mode.

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Defined in Extensibility.module/IMethodHandler.ts:41*

Determines whether this method shall be enlisted in 'supported-method-set' for item .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |  Hierarchy item returned from [DavContextBase.GetHierarchyItem](davcontextbase#gethierarchyitem) or null. |

**Returns:** `boolean`
indicating whether this handler implementation can handle request for the item.

___
<a id="processrequest"></a>

###  ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `void`

*Defined in Extensibility.module/IMethodHandler.ts:34*

Enables processing of HTTP Web requests by a custom handler.
*__remarks__*: The [IMethodHandler.ProcessRequest](extensibility.imethodhandler#processrequest) method is called by the engine during [DavEngine.Run](davengine#run) call. The hierarchy item returned from [DavContextBase.GetHierarchyItem](davcontextbase#gethierarchyitem) is passed to this method. If [DavContextBase.GetHierarchyItem](davcontextbase#gethierarchyitem) returns null the null is passed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Instance of your context class derived from [DavContextBase](davcontextbase) class. |
| item | [IHierarchyItem](ihierarchyitem) |  Hierarchy item returned from [DavContextBase.GetHierarchyItem](davcontextbase#gethierarchyitem) or null. |

**Returns:** `void`

___

