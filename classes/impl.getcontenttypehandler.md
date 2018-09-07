[ithit.webdav.server](../wiki) > [Impl](impl) > [GetContentTypeHandler](impl.getcontenttypehandler)

# Class: GetContentTypeHandler

## Hierarchy

 [PropertyHandlerBase](impl.propertyhandlerbase)

**↳ GetContentTypeHandler**

## Implements

* [IPropertyHandler](extensibility.ipropertyhandler)

## Index

### Accessors

* [IncludeInAllProp](impl.getcontenttypehandler#includeinallprop)
* [IsReadonly](impl.getcontenttypehandler#isreadonly)

### Methods

* [AppliesTo](impl.getcontenttypehandler#appliesto)
* [Update](impl.getcontenttypehandler#update)
* [Write](impl.getcontenttypehandler#write)

---

## Accessors

<a id="includeinallprop"></a>

###  IncludeInAllProp

getIncludeInAllProp(): `boolean`

*Overrides [PropertyHandlerBase](impl.propertyhandlerbase).[IncludeInAllProp](impl.propertyhandlerbase#includeinallprop)*

*Defined in Impl/PropertyHandlers/Class1/GetContentTypeHandler.ts:23*

**Returns:** `boolean`

___
<a id="isreadonly"></a>

###  IsReadonly

getIsReadonly(): `boolean`

*Inherited from [PropertyHandlerBase](impl.propertyhandlerbase).[IsReadonly](impl.propertyhandlerbase#isreadonly)*

*Defined in Impl/PropertyHandlers/PropertyHandlerBase.ts:24*

**Returns:** `boolean`

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[AppliesTo](extensibility.ipropertyhandler#appliesto)*

*Overrides [PropertyHandlerBase](impl.propertyhandlerbase).[AppliesTo](impl.propertyhandlerbase#appliesto)*

*Defined in Impl/PropertyHandlers/Class1/GetContentTypeHandler.ts:14*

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

*Implementation of [IPropertyHandler](extensibility.ipropertyhandler).[Write](extensibility.ipropertyhandler#write)*

*Overrides [PropertyHandlerBase](impl.propertyhandlerbase).[Write](impl.propertyhandlerbase#write)*

*Defined in Impl/PropertyHandlers/Class1/GetContentTypeHandler.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ihierarchyitem) |
| context | [DavContextBase](davcontextbase) |

**Returns:** `void`

___

