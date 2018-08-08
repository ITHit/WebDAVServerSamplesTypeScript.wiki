[ithit.webdav.server](../README.md) > [IPropertyHandler](../interfaces/ipropertyhandler.md)

# Interface: IPropertyHandler

Provides point of extension to PROPFIND, PROPPATCH requests.
*__remarks__*: If you need to implement your own live property, implement this interface and register it with @see DavEngineAsync.RegisterPropertyHandler method. Engine will call this handler when it needs to read/write the property.

## Hierarchy

**IPropertyHandler**

## Index

### Properties

* [IncludeInAllProp](ipropertyhandler.md#includeinallprop)
* [IsReadonly](ipropertyhandler.md#isreadonly)

### Methods

* [AppliesTo](ipropertyhandler.md#appliesto)
* [UpdateAsync](ipropertyhandler.md#updateasync)
* [WriteAsync](ipropertyhandler.md#writeasync)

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

▸ **AppliesTo**(item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*): `boolean`

*Defined in Extensibility/IPropertyHandler.ts:40*

Determines whether this property can be set/retrieved form an item.

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |

**Returns:** `boolean`
true if the property applies to the item.

___
<a id="updateasync"></a>

###  UpdateAsync

▸ **UpdateAsync**(context: *[DavContextBase](../classes/davcontextbase.md)*, item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*, value: *`string`*): `Promise`<`any`>

*Defined in Extensibility/IPropertyHandler.ts:33*

Updates value of property.

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](../classes/davcontextbase.md) |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |
| value | `string` |

**Returns:** `Promise`<`any`>

___
<a id="writeasync"></a>

###  WriteAsync

▸ **WriteAsync**(writer: *`WriteStream`*, item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*, context: *[DavContextBase](../classes/davcontextbase.md)*): `Promise`<`any`>

*Defined in Extensibility/IPropertyHandler.ts:25*

Writes property value to xml writer.
*__remarks__*: Property writer shall retrieve and validate all values first and only then write anything to writer. Otherwise exception may be thrown while retrieving properties and output XML will be broken.

**Parameters:**

| Param | Type |
| ------ | ------ |
| writer | `WriteStream` |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |
| context | [DavContextBase](../classes/davcontextbase.md) |

**Returns:** `Promise`<`any`>

___

