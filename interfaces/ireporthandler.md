[ithit.webdav.server](../wiki) > [IReportHandler](ireporthandler)

# Interface: IReportHandler

Provides point of extension to REPORT requests.
*__remarks__*: If you need to implement your own report, implement this interface and register it with {@link DavEngineAsync#RegisterReportHandler} method. Engine will call this handler when it needs to execute a report.

## Hierarchy

**IReportHandler**

## Index

### Methods

* [AppliesTo](ireporthandler#appliesto)
* [HandleReportAsync](ireporthandler#handlereportasync)

---

## Methods

<a id="appliesto"></a>

###  AppliesTo

▸ **AppliesTo**(item: *[IHierarchyItemAsync](ihierarchyitemasync)*): `boolean`

*Defined in [Extensibility/IReportHandler.ts:21](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IReportHandler.ts#L21)*

Determines whether this report can be executed for an item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | [IHierarchyItemAsync](ihierarchyitemasync) |  Item to determine whether the report applies to it. |

**Returns:** `boolean`
true if the report applies to the item.

___
<a id="handlereportasync"></a>

###  HandleReportAsync

▸ **HandleReportAsync**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItemAsync](ihierarchyitemasync)*, reportElement: *`string`*): `Promise`<`any`>

*Defined in [Extensibility/IReportHandler.ts:29](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/IReportHandler.ts#L29)*

Generates report response.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Context. |
| item | [IHierarchyItemAsync](ihierarchyitemasync) |  Item for which request is sent. |
| reportElement | `string` |  Root request XML element. |

**Returns:** `Promise`<`any`>

___

