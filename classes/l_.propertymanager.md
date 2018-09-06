[ithit.webdav.server](../wiki) > [L:](l_) > [PropertyManager](l_.propertymanager)

# Class: PropertyManager

## Hierarchy

**PropertyManager**

## Index

### Methods

* [IsReadonly](l_.propertymanager#isreadonly)
* [UpdateProperty](l_.propertymanager#updateproperty)
* [WriteProperty](l_.propertymanager#writeproperty)

---

## Methods

<a id="isreadonly"></a>

### `<Static>` IsReadonly

▸ **IsReadonly**(name: *[PropertyName](l_.propertyname)*, engine: *[DavEngine](l_.davengine)*): `boolean`

*Defined in Impl/PropertyHandlers/PropertyManager.ts:42*

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | [PropertyName](l_.propertyname) |
| engine | [DavEngine](l_.davengine) |

**Returns:** `boolean`

___
<a id="updateproperty"></a>

### `<Static>` UpdateProperty

▸ **UpdateProperty**(propName: *[PropertyName](l_.propertyname)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, value: *`Element`*, context: *[DavContextBase](l_.davcontextbase)*): `boolean`

*Defined in Impl/PropertyHandlers/PropertyManager.ts:20*

**Parameters:**

| Param | Type |
| ------ | ------ |
| propName | [PropertyName](l_.propertyname) |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| value | `Element` |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `boolean`

___
<a id="writeproperty"></a>

### `<Static>` WriteProperty

▸ **WriteProperty**(w: *`any`*, propName: *[PropertyName](l_.propertyname)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, context: *[DavContextBase](l_.davcontextbase)*): `boolean`

*Defined in Impl/PropertyHandlers/PropertyManager.ts:8*

**Parameters:**

| Param | Type |
| ------ | ------ |
| w | `any` |
| propName | [PropertyName](l_.propertyname) |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `boolean`

___

