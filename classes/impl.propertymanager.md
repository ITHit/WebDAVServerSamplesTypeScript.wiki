[ithit.webdav.server](../wiki) > [Impl](impl) > [PropertyManager](impl.propertymanager)

# Class: PropertyManager

## Hierarchy

**PropertyManager**

## Index

### Methods

* [IsReadonly](impl.propertymanager#isreadonly)
* [UpdateProperty](impl.propertymanager#updateproperty)
* [WriteProperty](impl.propertymanager#writeproperty)

---

## Methods

<a id="isreadonly"></a>

### `<Static>` IsReadonly

▸ **IsReadonly**(name: *[PropertyName](propertyname)*, engine: *[DavEngine](davengine)*): `boolean`

*Defined in Impl.module/PropertyHandlers/PropertyManager.ts:42*

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | [PropertyName](propertyname) |
| engine | [DavEngine](davengine) |

**Returns:** `boolean`

___
<a id="updateproperty"></a>

### `<Static>` UpdateProperty

▸ **UpdateProperty**(propName: *[PropertyName](propertyname)*, item: *[IHierarchyItem](ihierarchyitem)*, value: *`Element`*, context: *[DavContextBase](davcontextbase)*): `boolean`

*Defined in Impl.module/PropertyHandlers/PropertyManager.ts:20*

**Parameters:**

| Param | Type |
| ------ | ------ |
| propName | [PropertyName](propertyname) |
| item | [IHierarchyItem](ihierarchyitem) |
| value | `Element` |
| context | [DavContextBase](davcontextbase) |

**Returns:** `boolean`

___
<a id="writeproperty"></a>

### `<Static>` WriteProperty

▸ **WriteProperty**(w: *`any`*, propName: *[PropertyName](propertyname)*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `boolean`

*Defined in Impl.module/PropertyHandlers/PropertyManager.ts:8*

**Parameters:**

| Param | Type |
| ------ | ------ |
| w | `any` |
| propName | [PropertyName](propertyname) |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `boolean`

___

