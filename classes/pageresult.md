[ithit.webdav.server](../wiki) > [PageResult](pageresult)

# Class: PageResult

Represents result of paging.

## Hierarchy

**PageResult**

## Index

### Constructors

* [constructor](pageresult#constructor)

### Properties

* [Items](pageresult#items)
* [TotalNumber](pageresult#totalnumber)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PageResult**(items: *`IEnumerable`<[IHierarchyItem](ihierarchyitem)>*, totalNumber: *`number`*): [PageResult](pageresult)

*Defined in Paging/PageResult.ts:12*

Initializes a new instance of the @see PageResult class with items and totalNumber.

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `IEnumerable`<[IHierarchyItem](ihierarchyitem)> |
| totalNumber | `number` |

**Returns:** [PageResult](pageresult)

___

## Properties

<a id="items"></a>

###  Items

**● Items**: *`IEnumerable`<[IHierarchyItem](ihierarchyitem)>*

*Defined in Paging/PageResult.ts:9*

List of {@link IHierarchyItemAsync} items. Each item represents a file or a folder item.

___
<a id="totalnumber"></a>

###  TotalNumber

**● TotalNumber**: *`number`*

*Defined in Paging/PageResult.ts:12*

Total number of items.

___

