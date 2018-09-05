[ithit.webdav.server](../wiki) > [MyCustomGetHandler](mycustomgethandler)

# Class: MyCustomGetHandler

This handler processes GET and HEAD requests to folders returning custom HTML page.

## Hierarchy

**MyCustomGetHandler**

## Implements

* [IMethodHandler](extensibility.imethodhandler)

## Index

### Constructors

* [constructor](mycustomgethandler#constructor)

### Properties

* [OriginalHandler](mycustomgethandler#originalhandler)

### Accessors

* [EnableInputDebugLogging](mycustomgethandler#enableinputdebuglogging)
* [EnableOutputBuffering](mycustomgethandler#enableoutputbuffering)
* [EnableOutputDebugLogging](mycustomgethandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](mycustomgethandler#appliesto)
* [ProcessRequest](mycustomgethandler#processrequest)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MyCustomGetHandler**(contentRootPathFolder: *`string`*): [MyCustomGetHandler](mycustomgethandler)

*Defined in MyCustomGetHandler.ts:40*

Creates instance of this class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| contentRootPathFolder | `string` |  Path to the folder where HTML files are located. |

**Returns:** [MyCustomGetHandler](mycustomgethandler)

___

## Properties

<a id="originalhandler"></a>

###  OriginalHandler

**● OriginalHandler**: *[IMethodHandler](extensibility.imethodhandler)*

*Defined in MyCustomGetHandler.ts:19*

Handler for GET and HEAD request registered with the engine before registering this one. We call this default handler to handle GET and HEAD for files, because this handler only handles GET and HEAD for folders.

___

## Accessors

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

getEnableInputDebugLogging(): `boolean`

*Defined in MyCustomGetHandler.ts:35*

Gets a value indicating whether the engine shall log request data.

**Returns:** `boolean`

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

getEnableOutputBuffering(): `boolean`

*Defined in MyCustomGetHandler.ts:25*

Gets a value indicating whether output shall be buffered to calculate content length. Don't buffer output to calculate content length.

**Returns:** `boolean`

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

getEnableOutputDebugLogging(): `boolean`

*Defined in MyCustomGetHandler.ts:30*

Gets a value indicating whether engine shall log response data (even if debug logging is on).

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](extensibility.imethodhandler).[AppliesTo](extensibility.imethodhandler#appliesto)*

*Defined in MyCustomGetHandler.ts:152*

This handler shall only be invoked for @see IFolderAsync items or if original handler (which this handler substitutes) shall be called for the item.
*__see__*: DavContextBaseAsync.GetHierarchyItemAsync for this request.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |  Instance of @see IHierarchyItemAsync which was returned by |

**Returns:** `boolean`
Returns @c  true if this handler can handler this item.

___
<a id="processrequest"></a>

###  ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `void`

*Implementation of [IMethodHandler](extensibility.imethodhandler).[ProcessRequest](extensibility.imethodhandler#processrequest)*

*Defined in MyCustomGetHandler.ts:64*

Handles GET and HEAD request.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Instace of [DavContextBase](davcontextbase). |
| item | [IHierarchyItem](ihierarchyitem) |  Instance of [IHierarchyItem](ihierarchyitem) which was returned by [DavContextBase.GetHierarchyItem](davcontextbase#gethierarchyitem) for this request. |

**Returns:** `void`

___

