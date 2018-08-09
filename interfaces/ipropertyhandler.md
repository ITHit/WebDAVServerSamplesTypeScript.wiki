[ithit.webdav.server](../wiki) > [IPropertyHandler](ipropertyhandler)

# Interface: IPropertyHandler

Provides point of extension to PROPFIND, PROPPATCH requests.
*__remarks__*: If you need to implement your own live property, implement this interface and register it with [DavEngine.RegisterPropertyHandler](davengine#registerpropertyhandler) method. Engine will call this handler when it needs to read/write the property.

## Hierarchy

**IPropertyHandler**

## Index

### Properties

* [IncludeInAllProp](ipropertyhandler#includeinallprop)
* [IsReadonly](ipropertyhandler#isreadonly)

### Methods

* [AppliesTo](ipropertyhandler#appliesto)
* [UpdateAsync](ipropertyhandler#updateasync)
* [WriteAsync](ipropertyhandler#writeasync)

---

## Properties

<a id="includeinallprop"></a>

###  IncludeInAllProp

**● IncludeInAllProp**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.ts:50*

Gets a value indicating whether the property shall be included in 'allprop' response.

___
<a id="isreadonly"></a>

###  IsReadonly

**● IsReadonly**: *`boolean`*

*Defined in Extensibility/IPropertyHandler.ts:45*

Gets a value indicating whether the property is readonly and cannot be updated.

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Defined in Extensibility/IPropertyHandler.ts:40*

Determines whether this property can be set/retrieved form an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |  Item to determine whether property applies to it. |

**Returns:** `boolean`
true if the property applies to the item.

___
<a id="updateasync"></a>

###  UpdateAsync

▸ **UpdateAsync**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*, value: *`string`*): `Promise`<`any`>

*Defined in Extensibility/IPropertyHandler.ts:33*

Updates value of property.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Context. |
| item | [IHierarchyItem](ihierarchyitem) |  Item in which to update property. |
| value | `string` |  Xml with property value. |

**Returns:** `Promise`<`any`>

___
<a id="writeasync"></a>

###  WriteAsync

▸ **WriteAsync**(writer: *`WriteStream`*, item: *[IHierarchyItem](ihierarchyitem)*, context: *[DavContextBase](davcontextbase)*): `Promise`<`any`>

*Defined in Extensibility/IPropertyHandler.ts:25*

Writes property value to xml writer.
*__remarks__*: Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `WriteStream` |  to which to write property value. |
| item | [IHierarchyItem](ihierarchyitem) |  Item for which to retrieve property. |
| context | [DavContextBase](davcontextbase) |  Context. |

**Returns:** `Promise`<`any`>

___

