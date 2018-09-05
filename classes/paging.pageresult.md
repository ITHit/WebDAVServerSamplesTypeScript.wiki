[ithit.webdav.server](../wiki) > [Paging](paging) > [PageResult](paging.pageresult)

# Class: PageResult

Represents result of paging.

## Hierarchy

**PageResult**

## Index

### Constructors

* [constructor](paging.pageresult#constructor)

### Properties

* [Items](paging.pageresult#items)
* [TotalNumber](paging.pageresult#totalnumber)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PageResult**(items: *`IEnumerable`<[IHierarchyItem](ihierarchyitem)>*, totalNumber: *`number`*): [PageResult](paging.pageresult)

*Defined in Paging.module/PageResult.ts:12*

Initializes a new instance of the @see PageResult class with items and totalNumber.

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `IEnumerable`<[IHierarchyItem](ihierarchyitem)> |
| totalNumber | `number` |

**Returns:** [PageResult](paging.pageresult)

___

## Properties

<a id="items"></a>

###  Items

**● Items**: *`IEnumerable`<[IHierarchyItem](ihierarchyitem)>*

*Defined in Paging.module/PageResult.ts:9*

List of {@link IHierarchyItemAsync} items. Each item represents a file or a folder item.

___
<a id="totalnumber"></a>

###  TotalNumber

**● TotalNumber**: *`number`*

*Defined in Paging.module/PageResult.ts:12*

Total number of items.

___

