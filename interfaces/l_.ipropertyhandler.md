[ithit.webdav.server](../wiki) > [L:](l_) > [IPropertyHandler](l_.ipropertyhandler)

# Interface: IPropertyHandler

Provides point of extension to PROPFIND, PROPPATCH requests.
*__remarks__*: If you need to implement your own live property, implement this interface and register it with [DavEngine.RegisterPropertyHandler](l_.davengine#registerpropertyhandler) method. Engine will call this handler when it needs to read/write the property.

## Hierarchy

**IPropertyHandler**

## Implemented by

* [CreationDateHandler](l_.creationdatehandler)
* [DisplayNameHandler](l_.displaynamehandler)
* [GetContentLengthHandler](l_.getcontentlengthhandler)
* [GetContentTypeHandler](l_.getcontenttypehandler)
* [GetLastModifiedHandler](l_.getlastmodifiedhandler)
* [LockDiscoveryHandler](l_.lockdiscoveryhandler)
* [PropertyHandlerBase](l_.propertyhandlerbase)
* [QuotaAvailableBytesHandler](l_.quotaavailablebyteshandler)
* [QuotaUsedBytesHandler](l_.quotausedbyteshandler)
* [ResourceTypeHandler](l_.resourcetypehandler)
* [SupportedLockHandler](l_.supportedlockhandler)

## Index

### Properties

* [IncludeInAllProp](l_.ipropertyhandler#includeinallprop)
* [IsReadonly](l_.ipropertyhandler#isreadonly)

### Methods

* [AppliesTo](l_.ipropertyhandler#appliesto)
* [Update](l_.ipropertyhandler#update)
* [Write](l_.ipropertyhandler#write)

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

▸ **AppliesTo**(item: *[IHierarchyItem](l_.ihierarchyitem)*): `boolean`

*Defined in Extensibility/IPropertyHandler.ts:39*

Determines whether this property can be set/retrieved form an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Item to determine whether property applies to it. |

**Returns:** `boolean`
true if the property applies to the item.

___
<a id="update"></a>

###  Update

▸ **Update**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, value: *`Element`*): `void`

*Defined in Extensibility/IPropertyHandler.ts:32*

Updates value of property.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |  Context. |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Item in which to update property. |
| value | `Element` |  Xml with property value. |

**Returns:** `void`

___
<a id="write"></a>

###  Write

▸ **Write**(writer: *`any`*, item: *[IHierarchyItem](l_.ihierarchyitem)*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Defined in Extensibility/IPropertyHandler.ts:24*

Writes property value to xml writer.
*__remarks__*: Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  to which to write property value. |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Item for which to retrieve property. |
| context | [DavContextBase](l_.davcontextbase) |  Context. |

**Returns:** `void`

___

