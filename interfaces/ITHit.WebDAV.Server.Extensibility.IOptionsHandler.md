[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [IOptionsHandler](ITHit.WebDAV.Server.Extensibility.IOptionsHandler)

# Interface: IOptionsHandler

Provides point of extension to OPTIONS request.

#####
*__description__*:   
If you need to implement your own extension to WebDAV and add token to DAV header in OPTIONS response, implement this interface and register it with [DavEngine.registerOptionsHandler](ITHit.WebDAV.Server.DavEngine#registeroptionshandler) method passing token as first argument to it. When building DAV header engine will call all registered options handlers to determine if this particular options is available for the item.

## Hierarchy

**IOptionsHandler**

## Index

### Methods

* [appliesTo](ITHit.WebDAV.Server.Extensibility.IOptionsHandler#appliesto)

---

## Methods

<a id="appliesto"></a>

###  appliesTo

▸ **appliesTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `boolean`

*Defined in Extensibility/IOptionsHandler.d.ts:20*

The method is called to determine if the option is available for the item and shall be enlisted in DAV header for OPTIONS response.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item for which request is made. |

**Returns:** `boolean`
<c>true</c>if option token shall be enlisted.

___

