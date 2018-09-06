[ithit.webdav.server](../wiki) > [L:](l_) > [QuotaAvailableBytesHandler](l_.quotaavailablebyteshandler)

# Class: QuotaAvailableBytesHandler

## Hierarchy

 [PropertyHandlerBase](l_.propertyhandlerbase)

**↳ QuotaAvailableBytesHandler**

## Implements

* [IPropertyHandler](l_.ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](l_.quotaavailablebyteshandler#includeinallprop)
* [IsReadonly](l_.quotaavailablebyteshandler#isreadonly)

### Methods

* [AppliesTo](l_.quotaavailablebyteshandler#appliesto)
* [Update](l_.quotaavailablebyteshandler#update)
* [Write](l_.quotaavailablebyteshandler#write)

---

## Accessors

<a id="includeinallprop"></a>

###  IncludeInAllProp

getIncludeInAllProp(): `boolean`

*Inherited from [PropertyHandlerBase](l_.propertyhandlerbase).[IncludeInAllProp](l_.propertyhandlerbase#includeinallprop)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:32*

**Returns:** `boolean`

___
<a id="isreadonly"></a>

###  IsReadonly

getIsReadonly(): `boolean`

*Overrides [PropertyHandlerBase](l_.propertyhandlerbase).[IsReadonly](l_.propertyhandlerbase#isreadonly)*

*Defined in Impl/PropertyHandlers/Quota/QuotaAvailableBytesHandler.ts:20*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `boolean`

*Implementation of [IPropertyHandler](l_.ipropertyhandler).[AppliesTo](l_.ipropertyhandler#appliesto)*

*Overrides [PropertyHandlerBase](l_.propertyhandlerbase).[AppliesTo](l_.propertyhandlerbase#appliesto)*

*Defined in Impl/PropertyHandlers/Quota/QuotaAvailableBytesHandler.ts:8*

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

*Inherited from [PropertyHandlerBase](l_.propertyhandlerbase).[Update](l_.propertyhandlerbase#update)*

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

###  Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](l_.ihierarchyitem)*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Implementation of [IPropertyHandler](l_.ipropertyhandler).[Write](l_.ipropertyhandler#write)*

*Overrides [PropertyHandlerBase](l_.propertyhandlerbase).[Write](l_.propertyhandlerbase#write)*

*Defined in Impl/PropertyHandlers/Quota/QuotaAvailableBytesHandler.ts:13*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| context | [DavContextBase](l_.davcontextbase) |

**Returns:** `void`

___

