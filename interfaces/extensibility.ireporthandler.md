[ithit.webdav.server](../wiki) > [Extensibility](extensibility) > [IReportHandler](extensibility.ireporthandler)

# Interface: IReportHandler

Provides point of extension to REPORT requests.
*__remarks__*: If you need to implement your own report, implement this interface and register it with [DavEngine.RegisterReportHandler](davengine#registerreporthandler) method. Engine will call this handler when it needs to execute a report.

## Hierarchy

**IReportHandler**

## Index

### Methods

* [AppliesTo](extensibility.ireporthandler#appliesto)
* [HandleReportAsync](extensibility.ireporthandler#handlereportasync)

---

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItem](ihierarchyitem)*): `boolean`

*Defined in Extensibility.module/IReportHandler.ts:21*

Determines whether this report can be executed for an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |  Item to determine whether the report applies to it. |

**Returns:** `boolean`
true if the report applies to the item.

___
<a id="handlereportasync"></a>

###  HandleReportAsync

▸ **HandleReportAsync**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*, reportElement: *`string`*): `Promise`<`any`>

*Defined in Extensibility.module/IReportHandler.ts:29*

Generates report response.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Context. |
| item | [IHierarchyItem](ihierarchyitem) |  Item for which request is sent. |
| reportElement | `string` |  Root request XML element. |

**Returns:** `Promise`<`any`>

___

