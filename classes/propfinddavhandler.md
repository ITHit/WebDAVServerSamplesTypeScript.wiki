[ithit.webdav.server](../wiki) > [PropfindDavHandler](propfinddavhandler)

# Class: PropfindDavHandler

## Hierarchy

 [BaseDavHandler](basedavhandler)

**↳ PropfindDavHandler**

## Implements

* [IMethodHandler](imethodhandler)

## Index

### Accessors

* [EnableInputDebugLogging](propfinddavhandler#enableinputdebuglogging)
* [EnableOutputBuffering](propfinddavhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](propfinddavhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](propfinddavhandler#appliesto)
* [GeneratePropfindResponse](propfinddavhandler#generatepropfindresponse)
* [ProcessRequest](propfinddavhandler#processrequest)

---

## Accessors

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

getEnableInputDebugLogging(): `boolean`

*Inherited from [BaseDavHandler](basedavhandler).[EnableInputDebugLogging](basedavhandler#enableinputdebuglogging)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:26*

**Returns:** `boolean`

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

getEnableOutputBuffering(): `boolean`

*Inherited from [BaseDavHandler](basedavhandler).[EnableOutputBuffering](basedavhandler#enableoutputbuffering)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:20*

**Returns:** `boolean`

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

getEnableOutputDebugLogging(): `boolean`

*Inherited from [BaseDavHandler](basedavhandler).[EnableOutputDebugLogging](basedavhandler#enableoutputdebuglogging)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:23*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](imethodhandler).[AppliesTo](imethodhandler#appliesto)*

*Overrides [BaseDavHandler](basedavhandler).[AppliesTo](basedavhandler#appliesto)*

*Defined in Impl/MethodHandlers/PropfindDAVHandler.ts:31*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `boolean`

___
<a id="generatepropfindresponse"></a>

###  GeneratePropfindResponse

▸ **GeneratePropfindResponse**(msWriter: *[MultistatusResponseWriter](multistatusresponsewriter)*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `Promise`<`void`>

*Defined in Impl/MethodHandlers/PropfindDAVHandler.ts:55*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msWriter | [MultistatusResponseWriter](multistatusresponsewriter) |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `Promise`<`void`>

___
<a id="processrequest"></a>

###  ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `void`

*Implementation of [IMethodHandler](imethodhandler).[ProcessRequest](imethodhandler#processrequest)*

*Overrides [BaseDavHandler](basedavhandler).[ProcessRequest](basedavhandler#processrequest)*

*Defined in Impl/MethodHandlers/PropfindDAVHandler.ts:35*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `void`

___

