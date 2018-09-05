[ithit.webdav.server](../wiki) > [Impl](impl) > [MultistatusResponseWriter](impl.multistatusresponsewriter)

# Class: MultistatusResponseWriter

## Hierarchy

**MultistatusResponseWriter**

## Index

### Constructors

* [constructor](impl.multistatusresponsewriter#constructor)

### Accessors

* [Writer](impl.multistatusresponsewriter#writer)

### Methods

* [AddPropStats](impl.multistatusresponsewriter#addpropstats)
* [AddStatusResponse](impl.multistatusresponsewriter#addstatusresponse)
* [EndMultiStatusResponse](impl.multistatusresponsewriter#endmultistatusresponse)
* [EndResponse](impl.multistatusresponsewriter#endresponse)
* [StartMultiStatusResponse](impl.multistatusresponsewriter#startmultistatusresponse)
* [StartResponse](impl.multistatusresponsewriter#startresponse)
* [WriteHref](impl.multistatusresponsewriter#writehref)
* [WriteItemHref](impl.multistatusresponsewriter#writeitemhref)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusResponseWriter**(engine: *[DavEngine](davengine)*, context: *[DavContextBase](davcontextbase)*, writer?: *`any`*): [MultistatusResponseWriter](impl.multistatusresponsewriter)

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:26*

**Parameters:**

| Param | Type |
| ------ | ------ |
| engine | [DavEngine](davengine) |
| context | [DavContextBase](davcontextbase) |
| `Optional` writer | `any` |

**Returns:** [MultistatusResponseWriter](impl.multistatusresponsewriter)

___

## Accessors

<a id="writer"></a>

###  Writer

getWriter(): `any`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:36*

**Returns:** `any`

___

## Methods

<a id="addpropstats"></a>

###  AddPropStats

▸ **AddPropStats**(propStats: *`IList`<[PropStat](impl.propstat)>*): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:77*

**Parameters:**

| Param | Type |
| ------ | ------ |
| propStats | `IList`<[PropStat](impl.propstat)> |

**Returns:** `void`

___
<a id="addstatusresponse"></a>

###  AddStatusResponse

▸ **AddStatusResponse**(item: * [ItemExceptionResponse](impl.itemexceptionresponse) &#124; [ItemResponse](impl.itemresponse) &#124; [PropStatResponse](impl.propstatresponse)*): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:65*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item |  [ItemExceptionResponse](impl.itemexceptionresponse) &#124; [ItemResponse](impl.itemresponse) &#124; [PropStatResponse](impl.propstatresponse)|

**Returns:** `void`

___
<a id="endmultistatusresponse"></a>

###  EndMultiStatusResponse

▸ **EndMultiStatusResponse**(): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:144*

**Returns:** `void`

___
<a id="endresponse"></a>

###  EndResponse

▸ **EndResponse**(): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:61*

**Returns:** `void`

___
<a id="startmultistatusresponse"></a>

###  StartMultiStatusResponse

▸ **StartMultiStatusResponse**(includePagingNamespace?: *`boolean`*): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:40*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Default value` includePagingNamespace | `boolean` | false |

**Returns:** `void`

___
<a id="startresponse"></a>

###  StartResponse

▸ **StartResponse**(path: *`string`*): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:56*

**Parameters:**

| Param | Type |
| ------ | ------ |
| path | `string` |

**Returns:** `void`

___
<a id="writehref"></a>

###  WriteHref

▸ **WriteHref**(path: *`string`*): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:156*

**Parameters:**

| Param | Type |
| ------ | ------ |
| path | `string` |

**Returns:** `void`

___
<a id="writeitemhref"></a>

###  WriteItemHref

▸ **WriteItemHref**(uploadItem: *[IHierarchyItem](ihierarchyitem)*): `void`

*Defined in Impl.module/Util/MultistatusResponseWriter.ts:152*

**Parameters:**

| Param | Type |
| ------ | ------ |
| uploadItem | [IHierarchyItem](ihierarchyitem) |

**Returns:** `void`

___

