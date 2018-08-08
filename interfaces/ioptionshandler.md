[ithit.webdav.server](../README.md) > [IOptionsHandler](../interfaces/ioptionshandler.md)

# Interface: IOptionsHandler

Provides point of extension to OPTIONS request.
*__remarks__*: If you need to implement your own extension to WebDAV and add token to DAV header in OPTIONS response, implement this interface and register it with @see DavEngineAsync.RegisterOptionsHandler method passing token as first argument to it. When building DAV header engine will call all registered options handlers to determine if this particular options is available for the item.

## Hierarchy

**IOptionsHandler**

## Index

### Methods

* [AppliesTo](ioptionshandler.md#appliesto)

---

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*): `boolean`

*Defined in Extensibility/IOptionsHandler.ts:23*

The method is called to determine if the option is available for the item and shall be enlisted in DAV header for OPTIONS response.

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |

**Returns:** `boolean`
true if option token shall be enlisted.

___

