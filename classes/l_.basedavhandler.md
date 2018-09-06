[ithit.webdav.server](../wiki) > [L:](l_) > [BaseDavHandler](l_.basedavhandler)

# Class: BaseDavHandler

Summary description for BaseDAVHandler.

## Hierarchy

**BaseDavHandler**

↳  [PropfindDavHandler](l_.propfinddavhandler)

## Implements

* [IMethodHandler](l_.imethodhandler)

## Index

### Accessors

* [EnableInputDebugLogging](l_.basedavhandler#enableinputdebuglogging)
* [EnableOutputBuffering](l_.basedavhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](l_.basedavhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](l_.basedavhandler#appliesto)
* [ProcessRequest](l_.basedavhandler#processrequest)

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

▸ **AppliesTo**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](l_.imethodhandler).[AppliesTo](l_.imethodhandler#appliesto)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:19*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `boolean`

___
<a id="processrequest"></a>

### `<Abstract>` ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*): `any`

*Implementation of [IMethodHandler](l_.imethodhandler).[ProcessRequest](l_.imethodhandler#processrequest)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `any`

___

