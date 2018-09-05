[ithit.webdav.server](../wiki) > [Impl](impl) > [PropfindDavHandler](impl.propfinddavhandler)

# Class: PropfindDavHandler

## Hierarchy

 [BaseDavHandler](impl.basedavhandler)

**↳ PropfindDavHandler**

## Implements

* [IMethodHandler](extensibility.imethodhandler)

## Index

### Accessors

* [EnableInputDebugLogging](impl.propfinddavhandler#enableinputdebuglogging)
* [EnableOutputBuffering](impl.propfinddavhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](impl.propfinddavhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](impl.propfinddavhandler#appliesto)
* [GeneratePropfindResponse](impl.propfinddavhandler#generatepropfindresponse)
* [ProcessRequest](impl.propfinddavhandler#processrequest)

---

## Accessors

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

getEnableInputDebugLogging(): `boolean`

*Inherited from [BaseDavHandler](impl.basedavhandler).[EnableInputDebugLogging](impl.basedavhandler#enableinputdebuglogging)*

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:26*

**Returns:** `boolean`

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

getEnableOutputBuffering(): `boolean`

*Inherited from [BaseDavHandler](impl.basedavhandler).[EnableOutputBuffering](impl.basedavhandler#enableoutputbuffering)*

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:20*

**Returns:** `boolean`

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

getEnableOutputDebugLogging(): `boolean`

*Inherited from [BaseDavHandler](impl.basedavhandler).[EnableOutputDebugLogging](impl.basedavhandler#enableoutputdebuglogging)*

*Defined in Impl.module/MethodHandlers/BaseDAVHandler.ts:23*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](extensibility.imethodhandler).[AppliesTo](extensibility.imethodhandler#appliesto)*

*Overrides [BaseDavHandler](impl.basedavhandler).[AppliesTo](impl.basedavhandler#appliesto)*

*Defined in Impl.module/MethodHandlers/PropfindDAVHandler.ts:31*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `boolean`

___
<a id="generatepropfindresponse"></a>

###  GeneratePropfindResponse

▸ **GeneratePropfindResponse**(msWriter: *[MultistatusResponseWriter](impl.multistatusresponsewriter)*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `void`

*Defined in Impl.module/MethodHandlers/PropfindDAVHandler.ts:55*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msWriter | [MultistatusResponseWriter](impl.multistatusresponsewriter) |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___
<a id="processrequest"></a>

###  ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `void`

*Implementation of [IMethodHandler](extensibility.imethodhandler).[ProcessRequest](extensibility.imethodhandler#processrequest)*

*Overrides [BaseDavHandler](impl.basedavhandler).[ProcessRequest](impl.basedavhandler#processrequest)*

*Defined in Impl.module/MethodHandlers/PropfindDAVHandler.ts:35*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `void`

___

