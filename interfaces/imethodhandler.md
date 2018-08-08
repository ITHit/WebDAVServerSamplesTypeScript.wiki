[ithit.webdav.server](../README.md) > [IMethodHandler](../interfaces/imethodhandler.md)

# Interface: IMethodHandler

Represents HTTP method handler.
*__desc__*: The IT Hit WebDAV Server Engine allows creating custom HTTP handlers and replacing original engine handlers. To add or replace handler call {@link DavEngine#RegisterMethodHandler} method passing HTTP method name and object instance implementing. The original handler, if any, is returned from {@link DavEngine#RegisterMethodHandler} method.

*__desc__*: The @see ProcessRequestAsync method of this interface is called by the engine during {@link DavEngine#Run} call. The hierarchy item returned from @see DavContextBaseAsync.GetHierarchyItemAsync is passed to ProcessRequest method as a parameter.

*__remarks__*: The handler must call @see DavContextBaseAsync.BeforeResponseAsync when all update methods have been called and the handler is about to start writing response.

## Hierarchy

**IMethodHandler**

## Index

### Properties

* [EnableInputDebugLogging](imethodhandler.md#enableinputdebuglogging)
* [EnableOutputBuffering](imethodhandler.md#enableoutputbuffering)
* [EnableOutputDebugLogging](imethodhandler.md#enableoutputdebuglogging)

### Methods

* [AppliesTo](imethodhandler.md#appliesto)
* [ProcessRequestAsync](imethodhandler.md#processrequestasync)

---

## Properties

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

**● EnableInputDebugLogging**: *`boolean`*

*Defined in [Extensibility/IMethodHandler.ts:60](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/IMethodHandler.ts#L60)*

Determines whether input read by this handler shall be logged if debug logging is enabled.
*__returns__*: Boolean indicating whether input shall be logged in debug mode.

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

**● EnableOutputBuffering**: *`boolean`*

*Defined in [Extensibility/IMethodHandler.ts:48](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/IMethodHandler.ts#L48)*

Determines whether engine can buffer content to calculate content length.
*__returns__*: Boolean indicating whether content shall be buffered to calculated content length. Engine will look at this property only if @see DavEngineAsync.CalculateContentLength is true.

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

**● EnableOutputDebugLogging**: *`boolean`*

*Defined in [Extensibility/IMethodHandler.ts:54](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/IMethodHandler.ts#L54)*

Determines whether output produces by this handler shall be logged if debug logging is enabled.
*__returns__*: Boolean indicating whether output shall be logged in debug mode.

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*): `boolean`

*Defined in [Extensibility/IMethodHandler.ts:41](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/IMethodHandler.ts#L41)*

Determines whether this method shall be enlisted in 'supported-method-set' for item .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |  Hierarchy item returned from @see DavContextBaseAsync.GetHierarchyItemAsync or null. |

**Returns:** `boolean`
indicating whether this handler implementation can handle request for the item.

___
<a id="processrequestasync"></a>

###  ProcessRequestAsync

▸ **ProcessRequestAsync**(context: *[DavContextBase](../classes/davcontextbase.md)*, item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*): `Promise`<`any`>

*Defined in [Extensibility/IMethodHandler.ts:34](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/IMethodHandler.ts#L34)*

Enables processing of HTTP Web requests by a custom handler.
*__remarks__*: The @see ProcessRequestAsync method is called by the engine during {@link DavEngine#Run} call. The hierarchy item returned from @see DavContextBaseAsync.GetHierarchyItemAsync is passed to this method. If @see DavContextBaseAsync.GetHierarchyItemAsync returns null the null is passed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](../classes/davcontextbase.md) |  Instance of your context class derived from @see DavContextBaseAsync class. |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |  Hierarchy item returned from @see DavContextBaseAsync.GetHierarchyItemAsync or null. |

**Returns:** `Promise`<`any`>

___

