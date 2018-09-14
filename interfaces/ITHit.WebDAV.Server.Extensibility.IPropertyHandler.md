[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [IPropertyHandler](ITHit.WebDAV.Server.Extensibility.IPropertyHandler)

# Interface: IPropertyHandler

Provides point of extension to PROPFIND, PROPPATCH requests.

#####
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

*Defined in Extensibility/IPropertyHandler.d.ts:29*

Gets a value indicating whether the property shall be included in 'allprop' response.

#####

___
<a id="isreadonly"></a>

###  isReadonly

**● isReadonly**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.d.ts:24*

Gets a value indicating whether the property is readonly and cannot be updated.

#####

___

## Methods

<a id="appliesto"></a>

###  appliesTo

▸ **appliesTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `boolean`

*Defined in Extensibility/IPropertyHandler.d.ts:59*

Determines whether this property can be set/retrieved form an item.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item to determine whether property applies to it. |

**Returns:** `boolean`
<c>true</c> if the property applies to the item.

___
<a id="update"></a>

###  update

▸ **update**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, value: *`Element`*): `Promise`<`void`>

*Defined in Extensibility/IPropertyHandler.d.ts:51*

Updates value of property.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Context. |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item in which to update property. |
| value | `Element` |  Xml with property value. |

**Returns:** `Promise`<`void`>
.

___
<a id="write"></a>

###  write

▸ **write**(writer: *`any`*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `Promise`<`void`>

*Defined in Extensibility/IPropertyHandler.d.ts:41*

Writes property value to xml writer.

#####
*__remarks__*:   
Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  (System.Xml.XmlWriter) to which to write property value. |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item for which to retrieve property. |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Context. |

**Returns:** `Promise`<`void`>
.

___

