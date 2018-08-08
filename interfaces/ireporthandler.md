[ithit.webdav.server](../README.md) > [IReportHandler](../interfaces/ireporthandler.md)

# Interface: IReportHandler

Provides point of extension to REPORT requests.
*__remarks__*: If you need to implement your own report, implement this interface and register it with @see DavEngineAsync.RegisterReportHandler method. Engine will call this handler when it needs to execute a report.

## Hierarchy

**IReportHandler**

## Index

### Methods

* [AppliesTo](ireporthandler.md#appliesto)
* [HandleReportAsync](ireporthandler.md#handlereportasync)

---

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*): `boolean`

*Defined in Extensibility/IReportHandler.ts:21*

Determines whether this report can be executed for an item.

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |

**Returns:** `boolean`
true if the report applies to the item.

___
<a id="handlereportasync"></a>

###  HandleReportAsync

▸ **HandleReportAsync**(context: *[DavContextBase](../classes/davcontextbase.md)*, item: *[IHierarchyItemAsync](ihierarchyitemasync.md)*, reportElement: *`string`*): `Promise`<`any`>

*Defined in Extensibility/IReportHandler.ts:29*

Generates report response.

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](../classes/davcontextbase.md) |
| item | [IHierarchyItemAsync](ihierarchyitemasync.md) |
| reportElement | `string` |

**Returns:** `Promise`<`any`>

___

