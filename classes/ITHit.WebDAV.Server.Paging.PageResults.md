[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Paging](ITHit.WebDAV.Server.Paging) > [PageResults](ITHit.WebDAV.Server.Paging.PageResults)

# Class: PageResults

Represents a sinle page results returned from the and methods.

#####

## Hierarchy

**PageResults**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Paging.PageResults#constructor)

### Properties

* [page](ITHit.WebDAV.Server.Paging.PageResults#page)
* [totalNumber](ITHit.WebDAV.Server.Paging.PageResults#totalnumber)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PageResults**(page: *`IEnumerable`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)>*, totalNumber: *`number`*): [PageResults](ITHit.WebDAV.Server.Paging.PageResults)

*Defined in Paging/PageResults.d.ts:15*

**Parameters:**

| Param | Type |
| ------ | ------ |
| page | `IEnumerable`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)> |
| totalNumber | `number` |

**Returns:** [PageResults](ITHit.WebDAV.Server.Paging.PageResults)

___

## Properties

<a id="page"></a>

###  page

**● page**: *`IEnumerable`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)>*

*Defined in Paging/PageResults.d.ts:23*

Items that correspond to the requested page and sorting.

#####
*__returns__*: List of [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) items that represent items on a page.

___
<a id="totalnumber"></a>

### `<Optional>` totalNumber

**● totalNumber**: *`number`*

*Defined in Paging/PageResults.d.ts:29*

Total number of items in the folder or in search results.

#####
*__remarks__*:   

This number can be used by the client application to display number of pages available.

Set this property to null if total number of items is unknown. The total number of items will not be returned to the client in this case.

___

