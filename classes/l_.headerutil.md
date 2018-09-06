[ithit.webdav.server](../wiki) > [L:](l_) > [HeaderUtil](l_.headerutil)

# Class: HeaderUtil

## Hierarchy

**HeaderUtil**

## Index

### Methods

* [IfHeader](l_.headerutil#ifheader)
* [IfMatches](l_.headerutil#ifmatches)
* [IfNoneMatches](l_.headerutil#ifnonematches)
* [ProcessIfHeaders](l_.headerutil#processifheaders)
* [WriteEtag](l_.headerutil#writeetag)
* [WriteLastModified](l_.headerutil#writelastmodified)
* [trimChar](l_.headerutil#trimchar)

---

## Methods

<a id="ifheader"></a>

### `<Static>` IfHeader

▸ **IfHeader**(item: *[IHierarchyItem](l_.ihierarchyitem)*, ifMatch: *`string`*): `boolean`

*Defined in Impl/Util/HeaderUtil.ts:83*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| ifMatch | `string` |

**Returns:** `boolean`

___
<a id="ifmatches"></a>

### `<Static>` IfMatches

▸ **IfMatches**(item: *[IHierarchyItem](l_.ihierarchyitem)*, ifMatch: *`string`*): `boolean`

*Defined in Impl/Util/HeaderUtil.ts:62*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| ifMatch | `string` |

**Returns:** `boolean`

___
<a id="ifnonematches"></a>

### `<Static>` IfNoneMatches

▸ **IfNoneMatches**(item: *[IHierarchyItem](l_.ihierarchyitem)*, ifNotMatch: *`string`*): `boolean`

*Defined in Impl/Util/HeaderUtil.ts:41*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| ifNotMatch | `string` |

**Returns:** `boolean`

___
<a id="processifheaders"></a>

### `<Static>` ProcessIfHeaders

▸ **ProcessIfHeaders**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, ifNoneMatchStatus: *[DavStatus](l_.davstatus)*): `boolean`

*Defined in Impl/Util/HeaderUtil.ts:101*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| item | [IHierarchyItem](l_.ihierarchyitem) |
| ifNoneMatchStatus | [DavStatus](l_.davstatus) |

**Returns:** `boolean`

___
<a id="writeetag"></a>

### `<Static>` WriteEtag

▸ **WriteEtag**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*): `void`

*Defined in Impl/Util/HeaderUtil.ts:13*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `void`

___
<a id="writelastmodified"></a>

### `<Static>` WriteLastModified

▸ **WriteLastModified**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*): `void`

*Defined in Impl/Util/HeaderUtil.ts:25*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| item | [IHierarchyItem](l_.ihierarchyitem) |

**Returns:** `void`

___
<a id="trimchar"></a>

### `<Static>` trimChar

▸ **trimChar**(str: *`string`*, charToRemove: *`string`*): `string`

*Defined in Impl/Util/HeaderUtil.ts:29*

**Parameters:**

| Param | Type |
| ------ | ------ |
| str | `string` |
| charToRemove | `string` |

**Returns:** `string`

___

