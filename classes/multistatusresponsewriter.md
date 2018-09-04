[ithit.webdav.server](../wiki) > [MultistatusResponseWriter](multistatusresponsewriter)

# Class: MultistatusResponseWriter

## Hierarchy

**MultistatusResponseWriter**

## Index

### Constructors

* [constructor](multistatusresponsewriter#constructor)

### Accessors

* [Writer](multistatusresponsewriter#writer)

### Methods

* [AddPropStats](multistatusresponsewriter#addpropstats)
* [AddStatusResponse](multistatusresponsewriter#addstatusresponse)
* [EndMultiStatusResponse](multistatusresponsewriter#endmultistatusresponse)
* [EndResponse](multistatusresponsewriter#endresponse)
* [StartMultiStatusResponse](multistatusresponsewriter#startmultistatusresponse)
* [StartResponse](multistatusresponsewriter#startresponse)
* [WriteHref](multistatusresponsewriter#writehref)
* [WriteItemHref](multistatusresponsewriter#writeitemhref)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusResponseWriter**(engine: *[DavEngine](davengine)*, context: *[DavContextBase](davcontextbase)*, writer?: *`any`*): [MultistatusResponseWriter](multistatusresponsewriter)

*Defined in Impl/Util/MultistatusResponseWriter.ts:26*

**Parameters:**

| Param | Type |
| ------ | ------ |
| engine | [DavEngine](davengine) |
| context | [DavContextBase](davcontextbase) |
| `Optional` writer | `any` |

**Returns:** [MultistatusResponseWriter](multistatusresponsewriter)

___

## Accessors

<a id="writer"></a>

###  Writer

getWriter(): `any`

*Defined in Impl/Util/MultistatusResponseWriter.ts:36*

**Returns:** `any`

___

## Methods

<a id="addpropstats"></a>

###  AddPropStats

▸ **AddPropStats**(propStats: *`IList`<[PropStat](propstat)>*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:77*

**Parameters:**

| Param | Type |
| ------ | ------ |
| propStats | `IList`<[PropStat](propstat)> |

**Returns:** `void`

___
<a id="addstatusresponse"></a>

###  AddStatusResponse

▸ **AddStatusResponse**(item: * [ItemExceptionResponse](itemexceptionresponse) &#124; [ItemResponse](itemresponse) &#124; [PropStatResponse](propstatresponse)*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:65*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item |  [ItemExceptionResponse](itemexceptionresponse) &#124; [ItemResponse](itemresponse) &#124; [PropStatResponse](propstatresponse)|

**Returns:** `void`

___
<a id="endmultistatusresponse"></a>

###  EndMultiStatusResponse

▸ **EndMultiStatusResponse**(): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:144*

**Returns:** `void`

___
<a id="endresponse"></a>

###  EndResponse

▸ **EndResponse**(): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:61*

**Returns:** `void`

___
<a id="startmultistatusresponse"></a>

###  StartMultiStatusResponse

▸ **StartMultiStatusResponse**(includePagingNamespace?: *`boolean`*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:40*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Default value` includePagingNamespace | `boolean` | false |

**Returns:** `void`

___
<a id="startresponse"></a>

###  StartResponse

▸ **StartResponse**(path: *`string`*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:56*

**Parameters:**

| Param | Type |
| ------ | ------ |
| path | `string` |

**Returns:** `void`

___
<a id="writehref"></a>

###  WriteHref

▸ **WriteHref**(path: *`string`*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:156*

**Parameters:**

| Param | Type |
| ------ | ------ |
| path | `string` |

**Returns:** `void`

___
<a id="writeitemhref"></a>

###  WriteItemHref

▸ **WriteItemHref**(uploadItem: *[IHierarchyItem](ihierarchyitem)*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:152*

**Parameters:**

| Param | Type |
| ------ | ------ |
| uploadItem | [IHierarchyItem](ihierarchyitem) |

**Returns:** `void`

___

