[ithit.webdav.server](../wiki) > [Extensibility](extensibility) > [IOptionsHandler](extensibility.ioptionshandler)

# Interface: IOptionsHandler

Provides point of extension to OPTIONS request.
*__remarks__*: If you need to implement your own extension to WebDAV and add token to DAV header in OPTIONS response, implement this interface and register it with [DavEngine.RegisterOptionsHandler](davengine#registeroptionshandler) method passing token as first argument to it. When building DAV header engine will call all registered options handlers to determine if this particular options is available for the item.

## Hierarchy

**IOptionsHandler**

## Index

### Methods

* [AppliesTo](extensibility.ioptionshandler#appliesto)

---

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Defined in Extensibility.module/IOptionsHandler.ts:23*

The method is called to determine if the option is available for the item and shall be enlisted in DAV header for OPTIONS response.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |  Item for which request is made. |

**Returns:** `boolean`
true if option token shall be enlisted.

___

