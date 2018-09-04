[ithit.webdav.server](../wiki) > [GetContentLengthHandler](getcontentlengthhandler)

# Class: GetContentLengthHandler

## Hierarchy

 [PropertyHandlerBase](propertyhandlerbase)

**↳ GetContentLengthHandler**

## Implements

* [IPropertyHandler](ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](getcontentlengthhandler#includeinallprop)
* [IsReadonly](getcontentlengthhandler#isreadonly)

### Methods

* [AppliesTo](getcontentlengthhandler#appliesto)
* [Update](getcontentlengthhandler#update)
* [Write](getcontentlengthhandler#write)

---

## Accessors

<a id="includeinallprop"></a>

###  IncludeInAllProp

getIncludeInAllProp(): `boolean`

*Overrides [PropertyHandlerBase](propertyhandlerbase).[IncludeInAllProp](propertyhandlerbase#includeinallprop)*

*Defined in Impl/PropertyHandlers/Class1/GetContentLengthHandler.ts:24*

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

*Defined in Impl/PropertyHandlers/Class1/GetContentLengthHandler.ts:13*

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

*Defined in Impl/PropertyHandlers/Class1/GetContentLengthHandler.ts:17*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___

