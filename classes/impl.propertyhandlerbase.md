[ithit.webdav.server](../wiki) > [Impl](impl) > [PropertyHandlerBase](impl.propertyhandlerbase)

# Class: PropertyHandlerBase

## Hierarchy

**PropertyHandlerBase**

↳  [ResourceTypeHandler](impl.resourcetypehandler)

↳  [DisplayNameHandler](impl.displaynamehandler)

↳  [CreationDateHandler](impl.creationdatehandler)

↳  [GetLastModifiedHandler](impl.getlastmodifiedhandler)

↳  [SupportedLockHandler](impl.supportedlockhandler)

↳  [LockDiscoveryHandler](impl.lockdiscoveryhandler)

↳  [QuotaAvailableBytesHandler](impl.quotaavailablebyteshandler)

↳  [QuotaUsedBytesHandler](impl.quotausedbyteshandler)

↳  [GetContentLengthHandler](impl.getcontentlengthhandler)

↳  [GetContentTypeHandler](impl.getcontenttypehandler)

## Implements

* [IPropertyHandler](extensibility.ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](impl.propertyhandlerbase#includeinallprop)
* [IsReadonly](impl.propertyhandlerbase#isreadonly)

### Methods

* [AppliesTo](impl.propertyhandlerbase#appliesto)
* [Update](impl.propertyhandlerbase#update)
* [Write](impl.propertyhandlerbase#write)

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

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[AppliesTo](extensibility.ipropertyhandler#appliesto)*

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

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[Update](extensibility.ipropertyhandler#update)*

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

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[Write](extensibility.ipropertyhandler#write)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:16*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___

