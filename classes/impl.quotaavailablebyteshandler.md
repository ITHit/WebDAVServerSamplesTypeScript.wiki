[ithit.webdav.server](../wiki) > [Impl](impl) > [QuotaAvailableBytesHandler](impl.quotaavailablebyteshandler)

# Class: QuotaAvailableBytesHandler

## Hierarchy

 [PropertyHandlerBase](impl.propertyhandlerbase)

**↳ QuotaAvailableBytesHandler**

## Implements

* [IPropertyHandler](extensibility.ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](impl.quotaavailablebyteshandler#includeinallprop)
* [IsReadonly](impl.quotaavailablebyteshandler#isreadonly)

### Methods

* [AppliesTo](impl.quotaavailablebyteshandler#appliesto)
* [Update](impl.quotaavailablebyteshandler#update)
* [Write](impl.quotaavailablebyteshandler#write)

---

## Accessors

<a id="includeinallprop"></a>

###  IncludeInAllProp

getIncludeInAllProp(): `boolean`

*Inherited from [PropertyHandlerBase](impl.propertyhandlerbase).[IncludeInAllProp](impl.propertyhandlerbase#includeinallprop)*

*Defined in Impl.module/PropertyHandlers/PropertyHandlerBase.ts:32*

**Returns:** `boolean`

___
<a id="isreadonly"></a>

###  IsReadonly

getIsReadonly(): `boolean`

*Overrides [PropertyHandlerBase](impl.propertyhandlerbase).[IsReadonly](impl.propertyhandlerbase#isreadonly)*

*Defined in Impl.module/PropertyHandlers/Quota/QuotaAvailableBytesHandler.ts:20*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[AppliesTo](extensibility.ipropertyhandler#appliesto)*

*Overrides [PropertyHandlerBase](impl.propertyhandlerbase).[AppliesTo](impl.propertyhandlerbase#appliesto)*

*Defined in Impl.module/PropertyHandlers/Quota/QuotaAvailableBytesHandler.ts:8*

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

*Inherited from [PropertyHandlerBase](impl.propertyhandlerbase).[Update](impl.propertyhandlerbase#update)*

*Defined in Impl.module/PropertyHandlers/PropertyHandlerBase.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |
| value | `Element` |

**Returns:** `void`

___
<a id="write"></a>

###  Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `void`

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[Write](extensibility.ipropertyhandler#write)*

*Overrides [PropertyHandlerBase](impl.propertyhandlerbase).[Write](impl.propertyhandlerbase#write)*

*Defined in Impl.module/PropertyHandlers/Quota/QuotaAvailableBytesHandler.ts:13*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___

