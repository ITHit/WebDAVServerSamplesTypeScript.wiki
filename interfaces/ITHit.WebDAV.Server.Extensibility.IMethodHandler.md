[ithit.webdav.server](Home) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [IMethodHandler](ITHit.WebDAV.Server.Extensibility.IMethodHandler)

# Interface: IMethodHandler


Represents HTTP method handler.


 
 *__desc__*: The IT Hit WebDAV Server Engine allows creating custom HTTP handlers and replacing original engine handlers. To add or replace handler call [DavEngine.registerMethodHandler](ITHit.WebDAV.Server.DavEngine#registermethodhandler) method passing HTTP method name and object instance implementing. The original handler, if any, is returned from [DavEngine.registerMethodHandler](ITHit.WebDAV.Server.DavEngine#registermethodhandler) method.
 


 
 *__desc__*: The [IMethodHandler.processRequest](ITHit.WebDAV.Server.Extensibility.IMethodHandler#processrequest) method of this interface is called by the engine during [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) call. The hierarchy item returned from [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) is passed to ProcessRequest method as a parameter.
 



 *__remarks__*: 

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

*Defined in Extensibility/IMethodHandler.ts:43*


Determines whether input read by this handler shall be logged if debug logging is enabled.


 
 *__returns__*: Boolean indicating whether input shall be logged in debug mode.
 



___
<a id="enableoutputbuffering"></a>

###  enableOutputBuffering

**● enableOutputBuffering**: *`boolean`*

*Defined in Extensibility/IMethodHandler.ts:31*


Determines whether engine can buffer content to calculate content length.


 
 *__returns__*: Boolean indicating whether content shall be buffered to calculated content length. Engine will look at this property only if [DavEngine.calculateContentLength](ITHit.WebDAV.Server.DavEngine#calculatecontentlength) is true.
 



___
<a id="enableoutputdebuglogging"></a>

###  enableOutputDebugLogging

**● enableOutputDebugLogging**: *`boolean`*

*Defined in Extensibility/IMethodHandler.ts:37*


Determines whether output produces by this handler shall be logged if debug logging is enabled.


 
 *__returns__*: Boolean indicating whether output shall be logged in debug mode.
 



___

## Methods

<a id="appliesto"></a>

###  appliesTo

▸ **appliesTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `boolean`

*Defined in Extensibility/IMethodHandler.ts:58*


Determines whether this method shall be enlisted in 'supported-method-set' for item .


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Hierarchy item returned from [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) or null. |

**Returns:** `boolean`

___
<a id="processrequest"></a>

###  processRequest

▸ **processRequest**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `void`

*Defined in Extensibility/IMethodHandler.ts:52*


Enables processing of HTTP Web requests by a custom handler.



 *__remarks__*: 

The [IMethodHandler.processRequest](ITHit.WebDAV.Server.Extensibility.IMethodHandler#processrequest) method is called by the engine during [DavEngine.run](ITHit.WebDAV.Server.DavEngine#run) call. The hierarchy item returned from [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) is passed to this method. If [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) returns null the null is passed.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of your context class derived from [DavContextBase](ITHit.WebDAV.Server.DavContextBase) class. |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Hierarchy item returned from [DavContextBase.getHierarchyItem](ITHit.WebDAV.Server.DavContextBase#gethierarchyitem) or null. |

**Returns:** `void`

___

