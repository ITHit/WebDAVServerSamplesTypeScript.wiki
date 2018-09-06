[ithit.webdav.server](../wiki) > [L:](l_) > [PropertyHandlerBase](l_.propertyhandlerbase)

# Class: PropertyHandlerBase

## Hierarchy

**PropertyHandlerBase**

↳  [ResourceTypeHandler](l_.resourcetypehandler)

↳  [DisplayNameHandler](l_.displaynamehandler)

↳  [CreationDateHandler](l_.creationdatehandler)

↳  [GetLastModifiedHandler](l_.getlastmodifiedhandler)

↳  [SupportedLockHandler](l_.supportedlockhandler)

↳  [LockDiscoveryHandler](l_.lockdiscoveryhandler)

↳  [QuotaAvailableBytesHandler](l_.quotaavailablebyteshandler)

↳  [QuotaUsedBytesHandler](l_.quotausedbyteshandler)

↳  [GetContentLengthHandler](l_.getcontentlengthhandler)

↳  [GetContentTypeHandler](l_.getcontenttypehandler)

## Implements

* [IPropertyHandler](l_.ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](l_.propertyhandlerbase#includeinallprop)
* [IsReadonly](l_.propertyhandlerbase#isreadonly)

### Methods

* [AppliesTo](l_.propertyhandlerbase#appliesto)
* [Update](l_.propertyhandlerbase#update)
* [Write](l_.propertyhandlerbase#write)

---

## Accessors

<a id="includeinallprop"></a>

###  IncludeInAllProp

getIncludeInAllProp(): `boolean`

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:32*

**Returns:** `boolean`

___
<a id="isreadonly"></a>

###  IsReadonly

getIsReadonly(): `boolean`

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:24*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

### `<Abstract>` AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `boolean`

*Implementation of [IPropertyHandler](l_.ipropertyhandler).[AppliesTo](l_.ipropertyhandler#appliesto)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:22*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `boolean`

___
<a id="update"></a>

###  Update

▸ **Update**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, value: *`Element`*): `void`

*Implementation of [IPropertyHandler](l_.ipropertyhandler).[Update](l_.ipropertyhandler#update)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| value | `Element` |

**Returns:** `void`

___
<a id="write"></a>

### `<Abstract>` Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](l_.ihierarchyitem)*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Implementation of [IPropertyHandler](l_.ipropertyhandler).[Write](l_.ipropertyhandler#write)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:16*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `void`

___

