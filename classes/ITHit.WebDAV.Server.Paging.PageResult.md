[ithit.webdav.server](Home) > [Paging](ITHit.WebDAV.Server.Paging) > [PageResult](ITHit.WebDAV.Server.Paging.PageResult)

# Class: PageResult


Represents result of paging.

## Hierarchy

**PageResult**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Paging.PageResult#constructor)

### Properties

* [items](ITHit.WebDAV.Server.Paging.PageResult#items)
* [totalNumber](ITHit.WebDAV.Server.Paging.PageResult#totalnumber)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PageResult**(items: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)[]*, totalNumber: *`number`*): [PageResult](ITHit.WebDAV.Server.Paging.PageResult)

*Defined in Paging/PageResult.ts:15*


Initializes a new instance of the [PageResult](ITHit.WebDAV.Server.Paging.PageResult) class with items and totalNumber.


**Parameters:**

| Name | Type |
| ------ | ------ |
| items | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)[] |
| totalNumber | `number` |

**Returns:** [PageResult](ITHit.WebDAV.Server.Paging.PageResult)

___

## Properties

<a id="items"></a>

###  items

**● items**: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)[]*

*Defined in Paging/PageResult.ts:10*


List of [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) items. Each item represents a file or a folder item.


___
<a id="totalnumber"></a>

###  totalNumber

**● totalNumber**: *`number`*

*Defined in Paging/PageResult.ts:15*


Total number of items.


___

