[ithit.webdav.server](../wiki) > [L:](l_) > [MultistatusResponseWriter](l_.multistatusresponsewriter)

# Class: MultistatusResponseWriter

## Hierarchy

**MultistatusResponseWriter**

## Index

### Constructors

* [constructor](l_.multistatusresponsewriter#constructor)

### Accessors

* [Writer](l_.multistatusresponsewriter#writer)

### Methods

* [AddPropStats](l_.multistatusresponsewriter#addpropstats)
* [AddStatusResponse](l_.multistatusresponsewriter#addstatusresponse)
* [EndMultiStatusResponse](l_.multistatusresponsewriter#endmultistatusresponse)
* [EndResponse](l_.multistatusresponsewriter#endresponse)
* [StartMultiStatusResponse](l_.multistatusresponsewriter#startmultistatusresponse)
* [StartResponse](l_.multistatusresponsewriter#startresponse)
* [WriteHref](l_.multistatusresponsewriter#writehref)
* [WriteItemHref](l_.multistatusresponsewriter#writeitemhref)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusResponseWriter**(engine: *[DavEngine](l_.davengine)*, context: *[DavContextBase](l_.davcontextbase)*, writer?: *`any`*): [MultistatusResponseWriter](l_.multistatusresponsewriter)

*Defined in Impl/Util/MultistatusResponseWriter.ts:26*

**Parameters:**

| Param | Type |
| ------ | ------ |
| engine | [DavEngine](l_.davengine) |
| context | [DavContextBase](l_.davcontextbase) |
| `Optional` writer | `any` |

**Returns:** [MultistatusResponseWriter](l_.multistatusresponsewriter)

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

▸ **AddPropStats**(propStats: *`IList`<[PropStat](l_.propstat)>*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:77*

**Parameters:**

| Param | Type |
| ------ | ------ |
| propStats | `IList`<[PropStat](l_.propstat)> |

**Returns:** `void`

___
<a id="addstatusresponse"></a>

###  AddStatusResponse

▸ **AddStatusResponse**(item: * [ItemExceptionResponse](l_.itemexceptionresponse) &#124; [ItemResponse](l_.itemresponse) &#124; [PropStatResponse](l_.propstatresponse)*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:65*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item |  [ItemExceptionResponse](l_.itemexceptionresponse) &#124; [ItemResponse](l_.itemresponse) &#124; [PropStatResponse](l_.propstatresponse)|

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

▸ **WriteItemHref**(uploadItem: *[IHierarchyItem](l_.ihierarchyitem)*): `void`

*Defined in Impl/Util/MultistatusResponseWriter.ts:152*

**Parameters:**

| Param | Type |
| ------ | ------ |
| uploadItem | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `void`

___

