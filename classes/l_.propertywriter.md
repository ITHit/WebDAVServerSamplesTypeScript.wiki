[ithit.webdav.server](../wiki) > [L:](l_) > [PropertyWriter](l_.propertywriter)

# Class: PropertyWriter

## Hierarchy

**PropertyWriter**

## Index

### Methods

* [WritePropLockDiscovery](l_.propertywriter#writeproplockdiscovery)
* [WritePropMultistatusResponse](l_.propertywriter#writepropmultistatusresponse)
* [WriteProperites](l_.propertywriter#writeproperites)
* [instanceOfMultistatusException](l_.propertywriter#instanceofmultistatusexception)

---

## Methods

<a id="writeproplockdiscovery"></a>

### `<Static>` WritePropLockDiscovery

▸ **WritePropLockDiscovery**(writer: *`any`*, item: *[IHierarchyItem](l_.ihierarchyitem)*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Defined in Impl/Util/PropertyWriter.ts:120*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `void`

___
<a id="writepropmultistatusresponse"></a>

### `<Static>` WritePropMultistatusResponse

▸ **WritePropMultistatusResponse**(result: *`IEnumerable`<[IHierarchyItem](l_.ihierarchyitem)>*, props: *`IList`<[PropertyName](l_.propertyname)>*, engine: *[DavEngine](l_.davengine)*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Defined in Impl/Util/PropertyWriter.ts:103*

**Parameters:**

| Param | Type |
| ------ | ------ |
| result | `IEnumerable`<[IHierarchyItem](l_.ihierarchyitem)> |
| props | `IList`<[PropertyName](l_.propertyname)> |
| engine | [DavEngine](l_.davengine) |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `void`

___
<a id="writeproperites"></a>

### `<Static>` WriteProperites

▸ **WriteProperites**(msWriter: *[MultistatusResponseWriter](l_.multistatusresponsewriter)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, optionalProps: *`IEnumerable`<[PropertyName](l_.propertyname)>*, obligatoryProps: *`IEnumerable`<[PropertyName](l_.propertyname)>*, engine: *[DavEngine](l_.davengine)*, context: *[DavContextBase](l_.davcontextbase)*, allprop: *`boolean`*): `void`

*Defined in Impl/Util/PropertyWriter.ts:27*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msWriter | [MultistatusResponseWriter](l_.multistatusresponsewriter) |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| optionalProps | `IEnumerable`<[PropertyName](l_.propertyname)> |
| obligatoryProps | `IEnumerable`<[PropertyName](l_.propertyname)> |
| engine | [DavEngine](l_.davengine) |
| context | [DavContextBase](l_.davcontextbase) |
| allprop | `boolean` |

**Returns:** `void`

___
<a id="instanceofmultistatusexception"></a>

### `<Static>` instanceOfMultistatusException

▸ **instanceOfMultistatusException**(object: *`any`*): `boolean`

*Defined in Impl/Util/PropertyWriter.ts:99*

**Parameters:**

| Param | Type |
| ------ | ------ |
| object | `any` |

**Returns:** `boolean`

___

