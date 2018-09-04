[ithit.webdav.server](../wiki) > [CreationDateHandler](creationdatehandler)

# Class: CreationDateHandler

## Hierarchy

 [PropertyHandlerBase](propertyhandlerbase)

**↳ CreationDateHandler**

## Implements

* [IPropertyHandler](ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](creationdatehandler#includeinallprop)
* [IsReadonly](creationdatehandler#isreadonly)

### Methods

* [AppliesTo](creationdatehandler#appliesto)
* [Update](creationdatehandler#update)
* [Write](creationdatehandler#write)

---

## Accessors

<a id="includeinallprop"></a>

###  IncludeInAllProp

getIncludeInAllProp(): `boolean`

*Overrides [PropertyHandlerBase](propertyhandlerbase).[IncludeInAllProp](propertyhandlerbase#includeinallprop)*

*Defined in Impl/PropertyHandlers/DeltaV/CreationDateHandler.ts:22*

**Returns:** `boolean`

___
<a id="isreadonly"></a>

###  IsReadonly

getIsReadonly(): `boolean`

*Inherited from [PropertyHandlerBase](propertyhandlerbase).[IsReadonly](propertyhandlerbase#isreadonly)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:24*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IPropertyHandler](ipropertyhandler).[AppliesTo](ipropertyhandler#appliesto)*

*Overrides [PropertyHandlerBase](propertyhandlerbase).[AppliesTo](propertyhandlerbase#appliesto)*

*Defined in Impl/PropertyHandlers/DeltaV/CreationDateHandler.ts:8*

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

*Inherited from [PropertyHandlerBase](propertyhandlerbase).[Update](propertyhandlerbase#update)*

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

###  Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `void`

*Implementation of [IPropertyHandler](ipropertyhandler).[Write](ipropertyhandler#write)*

*Overrides [PropertyHandlerBase](propertyhandlerbase).[Write](propertyhandlerbase#write)*

*Defined in Impl/PropertyHandlers/DeltaV/CreationDateHandler.ts:12*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___

