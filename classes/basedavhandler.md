[ithit.webdav.server](../wiki) > [BaseDavHandler](basedavhandler)

# Class: BaseDavHandler

Summary description for BaseDAVHandler.

## Hierarchy

**BaseDavHandler**

↳  [PropfindDavHandler](propfinddavhandler)

## Implements

* [IMethodHandler](imethodhandler)

## Index

### Accessors

* [EnableInputDebugLogging](basedavhandler#enableinputdebuglogging)
* [EnableOutputBuffering](basedavhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](basedavhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](basedavhandler#appliesto)
* [ProcessRequest](basedavhandler#processrequest)

---

## Accessors

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

getEnableInputDebugLogging(): `boolean`

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:26*

**Returns:** `boolean`

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

getEnableOutputBuffering(): `boolean`

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:20*

**Returns:** `boolean`

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

getEnableOutputDebugLogging(): `boolean`

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:23*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

### `<Abstract>` AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](imethodhandler).[AppliesTo](imethodhandler#appliesto)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:19*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `boolean`

___
<a id="processrequest"></a>

### `<Abstract>` ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `any`

*Implementation of [IMethodHandler](imethodhandler).[ProcessRequest](imethodhandler#processrequest)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `any`

___

