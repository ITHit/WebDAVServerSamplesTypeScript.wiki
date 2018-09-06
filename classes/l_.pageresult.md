[ithit.webdav.server](../wiki) > [L:](l_) > [PageResult](l_.pageresult)

# Class: PageResult

Represents result of paging.

## Hierarchy

**PageResult**

## Index

### Constructors

* [constructor](l_.pageresult#constructor)

### Properties

* [Items](l_.pageresult#items)
* [TotalNumber](l_.pageresult#totalnumber)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PageResult**(items: *`IEnumerable`<[IHierarchyItem](l_.ihierarchyitem)>*, totalNumber: *`number`*): [PageResult](l_.pageresult)

*Defined in Paging/PageResult.ts:12*

Initializes a new instance of the @see PageResult class with items and totalNumber.

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `IEnumerable`<[IHierarchyItem](l_.ihierarchyitem)> |
| totalNumber | `number` |

**Returns:** [PageResult](l_.pageresult)

___

## Properties

<a id="items"></a>

###  Items

**● Items**: *`IEnumerable`<[IHierarchyItem](l_.ihierarchyitem)>*

*Defined in Paging/PageResult.ts:9*

List of {@link IHierarchyItemAsync} items. Each item represents a file or a folder item.

___
<a id="totalnumber"></a>

###  TotalNumber

**● TotalNumber**: *`number`*

*Defined in Paging/PageResult.ts:12*

Total number of items.

___

