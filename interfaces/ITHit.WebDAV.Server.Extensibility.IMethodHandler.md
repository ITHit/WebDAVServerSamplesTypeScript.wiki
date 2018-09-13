[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)

# Interface: IMethodHandler

Represents HTTP method handler.

#####
*__remarks__*:   

The IT Hit WebDAV Server Engine allows creating custom HTTP handlers and replacing original engine handlers. To add or replace handler call [DavEngine.registerMethodHandler](ITHit.WebDAV.Server.DavEngine#registermethodhandler) method passing HTTP method name and object instance implementing [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler) . The original handler, if any, is returned from [DavEngine.registerMethodHandler](ITHit.WebDAV.Server.DavEngine#registermethodhandler) method.

The [processRequest](ITHit.WebDAV.Server.Extensibility.IMethodHandler#processrequest) method of this interface is called by the engine during [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) call. The hierarchy item returned from [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) is passed to ProcessRequest method as a parameter.

The handler must call [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) when all update methods have been called and the handler is about to start writing response.

## Hierarchy

**IMethodHandler**

## Index

### Properties

* [enableInputDebugLogging](ITHit.WebDAV.Server.Extensibility.IMethodHandler#enableinputdebuglogging)
* [enableOutputBuffering](ITHit.WebDAV.Server.Extensibility.IMethodHandler#enableoutputbuffering)
* [enableOutputDebugLogging](ITHit.WebDAV.Server.Extensibility.IMethodHandler#enableoutputdebuglogging)

### Methods

* [appliesTo](ITHit.WebDAV.Server.Extensibility.IMethodHandler#appliesto)
* [processRequest](ITHit.WebDAV.Server.Extensibility.IMethodHandler#processrequest)

---

## Properties

<a id="enableinputdebuglogging"></a>

###  enableInputDebugLogging

**● enableInputDebugLogging**: *`boolean`*

*Defined in Extensibility/IMethodHandler.d.ts:47*

Determines whether input read by this handler shall be logged if debug logging is enabled.

#####
*__returns__*: Boolean indicating whether input shall be logged in debug mode.

___
<a id="enableoutputbuffering"></a>

###  enableOutputBuffering

**● enableOutputBuffering**: *`boolean`*

*Defined in Extensibility/IMethodHandler.d.ts:32*

Determines whether engine can buffer content to calculate content length.

#####
*__returns__*: Boolean indicating whether content shall be buffered to calculated content length. Engine will look at this property only if [DavEngine.calculateContentLength](ITHit.WebDAV.Server.DavEngine#calculatecontentlength) is true.

___
<a id="enableoutputdebuglogging"></a>

###  enableOutputDebugLogging

**● enableOutputDebugLogging**: *`boolean`*

*Defined in Extensibility/IMethodHandler.d.ts:40*

Determines whether output produces by this handler shall be logged if debug logging is enabled.

#####
*__returns__*: Boolean indicating whether output shall be logged in debug mode.

___

## Methods

<a id="appliesto"></a>

###  appliesTo

▸ **appliesTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `boolean`

*Defined in Extensibility/IMethodHandler.d.ts:68*

Determines whether this method shall be enlisted in 'supported-method-set' for .

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Hierarchy item returned from [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) or <b>null</b>. |

**Returns:** `boolean`
Boolean indicating whether this handler implementation can handle request for the item.

___
<a id="processrequest"></a>

###  processRequest

▸ **processRequest**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `Promise`<`void`>

*Defined in Extensibility/IMethodHandler.d.ts:59*

Enables processing of HTTP Web requests by a custom handler.

#####
*__remarks__*:   
The [processRequest](ITHit.WebDAV.Server.Extensibility.IMethodHandler#processrequest) method is called by the engine during [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) call. The hierarchy item returned from [getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) is passed to this method. If [getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) returns null the null is passed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of your context class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class. |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Hierarchy item returned from [getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) or <b>null</b>. |

**Returns:** `Promise`<`void`>
.

___

