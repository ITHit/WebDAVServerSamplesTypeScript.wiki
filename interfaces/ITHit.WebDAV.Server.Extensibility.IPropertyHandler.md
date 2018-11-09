[ithit.webdav.server](Home) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)

# Interface: IPropertyHandler


Provides point of extension to PROPFIND, PROPPATCH requests.



 *__remarks__*: 

If you need to implement your own live property, implement this interface and register it with [DavEngine.registerPropertyHandler](ITHit.WebDAV.Server.DavEngine#registerpropertyhandler) method. Engine will call this handler when it needs to read/write the property.
 


## Hierarchy

**IPropertyHandler**

## Index

### Properties

* [includeInAllProp](ITHit.WebDAV.Server.Extensibility.IPropertyHandler#includeinallprop)
* [isReadonly](ITHit.WebDAV.Server.Extensibility.IPropertyHandler#isreadonly)

### Methods

* [appliesTo](ITHit.WebDAV.Server.Extensibility.IPropertyHandler#appliesto)
* [update](ITHit.WebDAV.Server.Extensibility.IPropertyHandler#update)
* [write](ITHit.WebDAV.Server.Extensibility.IPropertyHandler#write)

---

## Properties

<a id="includeinallprop"></a>

###  includeInAllProp

**● includeInAllProp**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.ts:24*


Gets a value indicating whether the property shall be included in 'allprop' response.


___
<a id="isreadonly"></a>

###  isReadonly

**● isReadonly**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.ts:19*


Gets a value indicating whether the property is readonly and cannot be updated.


___

## Methods

<a id="appliesto"></a>

###  appliesTo

▸ **appliesTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `boolean`

*Defined in Extensibility/IPropertyHandler.ts:47*


Determines whether this property can be set/retrieved form an item.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item to determine whether property applies to it. |

**Returns:** `boolean`
true if the property applies to the item.

___
<a id="update"></a>

###  update

▸ **update**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, value: *`Element`*): `void`

*Defined in Extensibility/IPropertyHandler.ts:40*


Updates value of property.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Context. |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item in which to update property. |
| value | `Element` |  Xml with property value. |

**Returns:** `void`

___
<a id="write"></a>

###  write

▸ **write**(writer: *`any`*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `void`

*Defined in Extensibility/IPropertyHandler.ts:32*


Writes property value to xml writer.



 *__remarks__*: 

Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item for which to retrieve property. |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Context. |

**Returns:** `void`

___

