[ithit.webdav.server](../wiki) > [L:](l_) > [PropfindDavHandler](l_.propfinddavhandler)

# Class: PropfindDavHandler

## Hierarchy

 [BaseDavHandler](l_.basedavhandler)

**↳ PropfindDavHandler**

## Implements

* [IMethodHandler](l_.imethodhandler)

## Index

### Accessors

* [EnableInputDebugLogging](l_.propfinddavhandler#enableinputdebuglogging)
* [EnableOutputBuffering](l_.propfinddavhandler#enableoutputbuffering)
* [EnableOutputDebugLogging](l_.propfinddavhandler#enableoutputdebuglogging)

### Methods

* [AppliesTo](l_.propfinddavhandler#appliesto)
* [GeneratePropfindResponse](l_.propfinddavhandler#generatepropfindresponse)
* [ProcessRequest](l_.propfinddavhandler#processrequest)

---

## Accessors

<a id="enableinputdebuglogging"></a>

###  EnableInputDebugLogging

getEnableInputDebugLogging(): `boolean`

*Inherited from [BaseDavHandler](l_.basedavhandler).[EnableInputDebugLogging](l_.basedavhandler#enableinputdebuglogging)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:26*

**Returns:** `boolean`

___
<a id="enableoutputbuffering"></a>

###  EnableOutputBuffering

getEnableOutputBuffering(): `boolean`

*Inherited from [BaseDavHandler](l_.basedavhandler).[EnableOutputBuffering](l_.basedavhandler#enableoutputbuffering)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:20*

**Returns:** `boolean`

___
<a id="enableoutputdebuglogging"></a>

###  EnableOutputDebugLogging

getEnableOutputDebugLogging(): `boolean`

*Inherited from [BaseDavHandler](l_.basedavhandler).[EnableOutputDebugLogging](l_.basedavhandler#enableoutputdebuglogging)*

*Defined in Impl/MethodHandlers/BaseDAVHandler.ts:23*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `boolean`

*Implementation of [IMethodHandler](l_.imethodhandler).[AppliesTo](l_.imethodhandler#appliesto)*

*Overrides [BaseDavHandler](l_.basedavhandler).[AppliesTo](l_.basedavhandler#appliesto)*

*Defined in Impl/MethodHandlers/PropfindDAVHandler.ts:31*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `boolean`

___
<a id="generatepropfindresponse"></a>

###  GeneratePropfindResponse

▸ **GeneratePropfindResponse**(msWriter: *[MultistatusResponseWriter](l_.multistatusresponsewriter)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, context: *[DavContextBase](l_.davcontextbase)*): `Promise`<`void`>

*Defined in Impl/MethodHandlers/PropfindDAVHandler.ts:55*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msWriter | [MultistatusResponseWriter](l_.multistatusresponsewriter) |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `Promise`<`void`>

___
<a id="processrequest"></a>

###  ProcessRequest

▸ **ProcessRequest**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*): `void`

*Implementation of [IMethodHandler](l_.imethodhandler).[ProcessRequest](l_.imethodhandler#processrequest)*

*Overrides [BaseDavHandler](l_.basedavhandler).[ProcessRequest](l_.basedavhandler#processrequest)*

*Defined in Impl/MethodHandlers/PropfindDAVHandler.ts:35*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `void`

___

