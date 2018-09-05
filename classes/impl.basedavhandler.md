[ithit.webdav.server](../wiki) > [Impl](impl) > [BaseDavHandler](impl.basedavhandler)

# Class: BaseDavHandler

Summary description for BaseDAVHandler.

## Hierarchy

**BaseDavHandler**

↳  [PropfindDavHandler](impl.propfinddavhandler)

## Implements

* [IMethodHandler](extensibility.imethodhandler)

## Index

### Accessors

* [EnableInputDebugLogging](impl.basedavhandler#enableinputdebuglogging)
* [EnableOutputBuffering](impl.basedavhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](impl.basedavhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](impl.basedavhandler#appliesto)
* [ProcessRequest](impl.basedavhandler#processrequest)

---

## Accessors

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

getEnableInputDebugLogging(): `boolean`

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:26*

**Returns:** `boolean`

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

getEnableOutputBuffering(): `boolean`

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:20*

**Returns:** `boolean`

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

getEnableOutputDebugLogging(): `boolean`

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:23*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

### `<Abstract>` AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](extensibility.imethodhandler).[AppliesTo](extensibility.imethodhandler#appliesto)*

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:19*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `boolean`

___
<a id="processrequest"></a>

### `<Abstract>` ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `any`

*Implementation of [IMethodHandler](extensibility.imethodhandler).[ProcessRequest](extensibility.imethodhandler#processrequest)*

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `any`

___

