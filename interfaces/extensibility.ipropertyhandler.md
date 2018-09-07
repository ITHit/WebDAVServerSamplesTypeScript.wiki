[ithit.webdav.server](../wiki) > [Extensibility](extensibility) > [IPropertyHandler](extensibility.ipropertyhandler)

# Interface: IPropertyHandler

Provides point of extension to PROPFIND, PROPPATCH requests.

*__remarks__*: If you need to implement your own live property, implement this interface and register it with [DavEngine.RegisterPropertyHandler](davengine#registerpropertyhandler) method. Engine will call this handler when it needs to read/write the property.

## Hierarchy

**IPropertyHandler**

## Implemented by

* [CreationDateHandler](impl.creationdatehandler)
* [DisplayNameHandler](impl.displaynamehandler)
* [GetContentLengthHandler](impl.getcontentlengthhandler)
* [GetContentTypeHandler](impl.getcontenttypehandler)
* [GetLastModifiedHandler](impl.getlastmodifiedhandler)
* [LockDiscoveryHandler](impl.lockdiscoveryhandler)
* [PropertyHandlerBase](impl.propertyhandlerbase)
* [QuotaAvailableBytesHandler](impl.quotaavailablebyteshandler)
* [QuotaUsedBytesHandler](impl.quotausedbyteshandler)
* [ResourceTypeHandler](impl.resourcetypehandler)
* [SupportedLockHandler](impl.supportedlockhandler)

## Index

### Properties

* [IncludeInAllProp](extensibility.ipropertyhandler#includeinallprop)
* [IsReadonly](extensibility.ipropertyhandler#isreadonly)

### Methods

* [AppliesTo](extensibility.ipropertyhandler#appliesto)
* [Update](extensibility.ipropertyhandler#update)
* [Write](extensibility.ipropertyhandler#write)

---

## Properties

<a id="includeinallprop"></a>

###  IncludeInAllProp

**● IncludeInAllProp**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.ts:49*

Gets a value indicating whether the property shall be included in 'allprop' response.

___
<a id="isreadonly"></a>

###  IsReadonly

**● IsReadonly**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.ts:44*

Gets a value indicating whether the property is readonly and cannot be updated.

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Defined in Extensibility/IPropertyHandler.ts:39*

Determines whether this property can be set/retrieved form an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |  Item to determine whether property applies to it. |

**Returns:** `boolean`
true if the property applies to the item.

___
<a id="update"></a>

###  Update

▸ **Update**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*, value: *`Element`*): `void`

*Defined in Extensibility/IPropertyHandler.ts:32*

Updates value of property.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Context. |
| item | [IHierarchyItem](ihierarchyitem) |  Item in which to update property. |
| value | `Element` |  Xml with property value. |

**Returns:** `void`

___
<a id="write"></a>

###  Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `void`

*Defined in Extensibility/IPropertyHandler.ts:24*

Writes property value to xml writer.

*__remarks__*: Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  to which to write property value. |
| item | [IHierarchyItem](ihierarchyitem) |  Item for which to retrieve property. |
| context | [DavContextBase](davcontextbase) |  Context. |

**Returns:** `void`

___

