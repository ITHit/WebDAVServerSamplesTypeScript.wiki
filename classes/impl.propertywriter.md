[ithit.webdav.server](../wiki) > [Impl](impl) > [PropertyWriter](impl.propertywriter)

# Class: PropertyWriter

## Hierarchy

**PropertyWriter**

## Index

### Methods

* [WritePropLockDiscovery](impl.propertywriter#writeproplockdiscovery)
* [WritePropMultistatusResponse](impl.propertywriter#writepropmultistatusresponse)
* [WriteProperites](impl.propertywriter#writeproperites)
* [instanceOfMultistatusException](impl.propertywriter#instanceofmultistatusexception)

---

## Methods

<a id="writeproplockdiscovery"></a>

### `<Static>` WritePropLockDiscovery

▸ **WritePropLockDiscovery**(writer: *`any`*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `void`

*Defined in Impl.module/Util/PropertyWriter.ts:120*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___
<a id="writepropmultistatusresponse"></a>

### `<Static>` WritePropMultistatusResponse

▸ **WritePropMultistatusResponse**(result: *`IEnumerable`<[IHierarchyItem](ihierarchyitem)>*, props: *`IList`<[PropertyName](propertyname)>*, engine: *[DavEngine](davengine)*, context: *[DavContextBase](davcontextbase)*): `void`

*Defined in Impl.module/Util/PropertyWriter.ts:103*

**Parameters:**

| Param | Type |
| ------ | ------ |
| result | `IEnumerable`<[IHierarchyItem](ihierarchyitem)> |
| props | `IList`<[PropertyName](propertyname)> |
| engine | [DavEngine](davengine) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___
<a id="writeproperites"></a>

### `<Static>` WriteProperites

▸ **WriteProperites**(msWriter: *[MultistatusResponseWriter](impl.multistatusresponsewriter)*, item: *[IHierarchyItem](ihierarchyitem)*, optionalProps: *`IEnumerable`<[PropertyName](propertyname)>*, obligatoryProps: *`IEnumerable`<[PropertyName](propertyname)>*, engine: *[DavEngine](davengine)*, context: *[DavContextBase](davcontextbase)*, allprop: *`boolean`*): `void`

*Defined in Impl.module/Util/PropertyWriter.ts:27*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msWriter | [MultistatusResponseWriter](impl.multistatusresponsewriter) |
| item | [IHierarchyItem](ihierarchyitem) |
| optionalProps | `IEnumerable`<[PropertyName](propertyname)> |
| obligatoryProps | `IEnumerable`<[PropertyName](propertyname)> |
| engine | [DavEngine](davengine) |
| context | [DavContextBase](davcontextbase) |
| allprop | `boolean` |

**Returns:** `void`

___
<a id="instanceofmultistatusexception"></a>

### `<Static>` instanceOfMultistatusException

▸ **instanceOfMultistatusException**(object: *`any`*): `boolean`

*Defined in Impl.module/Util/PropertyWriter.ts:99*

**Parameters:**

| Param | Type |
| ------ | ------ |
| object | `any` |

**Returns:** `boolean`

___

