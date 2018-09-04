[ithit.webdav.server](../wiki) > [PropertyHandlerBase](propertyhandlerbase)

# Class: PropertyHandlerBase

## Hierarchy

**PropertyHandlerBase**

↳  [ResourceTypeHandler](resourcetypehandler)

↳  [DisplayNameHandler](displaynamehandler)

↳  [CreationDateHandler](creationdatehandler)

↳  [GetLastModifiedHandler](getlastmodifiedhandler)

↳  [SupportedLockHandler](supportedlockhandler)

↳  [LockDiscoveryHandler](lockdiscoveryhandler)

↳  [QuotaAvailableBytesHandler](quotaavailablebyteshandler)

↳  [QuotaUsedBytesHandler](quotausedbyteshandler)

↳  [GetContentLengthHandler](getcontentlengthhandler)

↳  [GetContentTypeHandler](getcontenttypehandler)

## Implements

* [IPropertyHandler](ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](propertyhandlerbase#includeinallprop)
* [IsReadonly](propertyhandlerbase#isreadonly)

### Methods

* [AppliesTo](propertyhandlerbase#appliesto)
* [Update](propertyhandlerbase#update)
* [Write](propertyhandlerbase#write)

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

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IPropertyHandler](ipropertyhandler).[AppliesTo](ipropertyhandler#appliesto)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:22*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `boolean`

___
<a id="update"></a>

###  Update

▸ **Update**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*, value: *`Element`*): `void`

*Implementation of [IPropertyHandler](ipropertyhandler).[Update](ipropertyhandler#update)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |
| value | `Element` |

**Returns:** `void`

___
<a id="write"></a>

### `<Abstract>` Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `void`

*Implementation of [IPropertyHandler](ipropertyhandler).[Write](ipropertyhandler#write)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:16*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___

