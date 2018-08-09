[ithit.webdav.server](../wiki) > [IPropertyHandler](ipropertyhandler)

# Interface: IPropertyHandler

Provides point of extension to PROPFIND, PROPPATCH requests.
*__remarks__*: If you need to implement your own live property, implement this interface and register it with {@link DavEngineAsync#RegisterPropertyHandler} method. Engine will call this handler when it needs to read/write the property.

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

*Defined in [Extensibility/IPropertyHandler.ts:50](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IPropertyHandler.ts#L50)*

Gets a value indicating whether the property shall be included in 'allprop' response.

___
<a id="isreadonly"></a>

###  IsReadonly

**● IsReadonly**: *`boolean`*

*Defined in [Extensibility/IPropertyHandler.ts:45](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IPropertyHandler.ts#L45)*

Gets a value indicating whether the property is readonly and cannot be updated.

___

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItemAsync](ihierarchyitemasync)*): `boolean`

*Defined in [Extensibility/IPropertyHandler.ts:40](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IPropertyHandler.ts#L40)*

Determines whether this property can be set/retrieved form an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItemAsync](ihierarchyitemasync) |  Item to determine whether property applies to it. |

**Returns:** `boolean`
true if the property applies to the item.

___
<a id="updateasync"></a>

###  UpdateAsync

▸ **UpdateAsync**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItemAsync](ihierarchyitemasync)*, value: *`string`*): `Promise`<`any`>

*Defined in [Extensibility/IPropertyHandler.ts:33](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IPropertyHandler.ts#L33)*

Updates value of property.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Context. |
| item | [IHierarchyItemAsync](ihierarchyitemasync) |  Item in which to update property. |
| value | `string` |  Xml with property value. |

**Returns:** `Promise`<`any`>

___
<a id="writeasync"></a>

###  WriteAsync

▸ **WriteAsync**(writer: *`WriteStream`*, item: *[IHierarchyItemAsync](ihierarchyitemasync)*, context: *[DavContextBase](davcontextbase)*): `Promise`<`any`>

*Defined in [Extensibility/IPropertyHandler.ts:25](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IPropertyHandler.ts#L25)*

Writes property value to xml writer.
*__remarks__*: Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `WriteStream` |  to which to write property value. |
| item | [IHierarchyItemAsync](ihierarchyitemasync) |  Item for which to retrieve property. |
| context | [DavContextBase](davcontextbase) |  Context. |

**Returns:** `Promise`<`any`>

___

