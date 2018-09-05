[ithit.webdav.server](../wiki) > [Impl](impl) > [HeaderUtil](impl.headerutil)

# Class: HeaderUtil

## Hierarchy

**HeaderUtil**

## Index

### Methods

* [IfHeader](impl.headerutil#ifheader)
* [IfMatches](impl.headerutil#ifmatches)
* [IfNoneMatches](impl.headerutil#ifnonematches)
* [ProcessIfHeaders](impl.headerutil#processifheaders)
* [WriteEtag](impl.headerutil#writeetag)
* [WriteLastModified](impl.headerutil#writelastmodified)
* [trimChar](impl.headerutil#trimchar)

---

## Methods

<a id="ifheader"></a>

### `<Static>` IfHeader

▸ **IfHeader**(item: *[IHierarchyItem](ihierarchyitem)*, ifMatch: *`string`*): `boolean`

*Defined in Impl.module/Util/HeaderUtil.ts:83*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |
| ifMatch | `string` |

**Returns:** `boolean`

___
<a id="ifmatches"></a>

### `<Static>` IfMatches

▸ **IfMatches**(item: *[IHierarchyItem](ihierarchyitem)*, ifMatch: *`string`*): `boolean`

*Defined in Impl.module/Util/HeaderUtil.ts:62*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |
| ifMatch | `string` |

**Returns:** `boolean`

___
<a id="ifnonematches"></a>

### `<Static>` IfNoneMatches

▸ **IfNoneMatches**(item: *[IHierarchyItem](ihierarchyitem)*, ifNotMatch: *`string`*): `boolean`

*Defined in Impl.module/Util/HeaderUtil.ts:41*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | [IHierarchyItem](ihierarchyitem) |
| ifNotMatch | `string` |

**Returns:** `boolean`

___
<a id="processifheaders"></a>

### `<Static>` ProcessIfHeaders

▸ **ProcessIfHeaders**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*, ifNoneMatchStatus: *[DavStatus](davstatus)*): `boolean`

*Defined in Impl.module/Util/HeaderUtil.ts:101*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |
| ifNoneMatchStatus | [DavStatus](davstatus) |

**Returns:** `boolean`

___
<a id="writeetag"></a>

### `<Static>` WriteEtag

▸ **WriteEtag**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `void`

*Defined in Impl.module/Util/HeaderUtil.ts:13*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `void`

___
<a id="writelastmodified"></a>

### `<Static>` WriteLastModified

▸ **WriteLastModified**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*): `void`

*Defined in Impl.module/Util/HeaderUtil.ts:25*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| item | [IHierarchyItem](ihierarchyitem) |

**Returns:** `void`

___
<a id="trimchar"></a>

### `<Static>` trimChar

▸ **trimChar**(str: *`string`*, charToRemove: *`string`*): `string`

*Defined in Impl.module/Util/HeaderUtil.ts:29*

**Parameters:**

| Param | Type |
| ------ | ------ |
| str | `string` |
| charToRemove | `string` |

**Returns:** `string`

___

