[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [IReportHandler](ITHit.WebDAV.Server.Extensibility.IReportHandler)

# Interface: IReportHandler

Provides point of extension to REPORT requests.

#####
*__remarks__*:   
If you need to implement your own report, implement this interface and register it with [DavEngine.registerReportHandler](ITHit.WebDAV.Server.DavEngine#registerreporthandler) method. Engine will call this handler when it needs to execute a report.

## Hierarchy

**IReportHandler**

## Index

### Methods

* [appliesTo](ITHit.WebDAV.Server.Extensibility.IReportHandler#appliesto)
* [handleReport](ITHit.WebDAV.Server.Extensibility.IReportHandler#handlereport)

---

## Methods

<a id="appliesto"></a>

###  appliesTo

▸ **appliesTo**(item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*): `boolean`

*Defined in Extensibility/IReportHandler.d.ts:27*

Determines whether this report can be executed for an item.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item to determine whether the report applies to it. |

**Returns:** `boolean`
<c>true</c> if the report applies to the item.

___
<a id="handlereport"></a>

###  handleReport

▸ **handleReport**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, reportElement: *`Element`*): `Promise`<`void`>

*Defined in Extensibility/IReportHandler.d.ts:37*

Generates report response.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Context. |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Item for which request is sent. |
| reportElement | `Element` |  Root request XML element. |

**Returns:** `Promise`<`void`>
.

___

