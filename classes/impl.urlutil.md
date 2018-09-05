[ithit.webdav.server](../wiki) > [Impl](impl) > [UrlUtil](impl.urlutil)

# Class: UrlUtil

## Hierarchy

**UrlUtil**

## Index

### Methods

* [CreateUrl](impl.urlutil#createurl)
* [GetItemByUrl](impl.urlutil#getitembyurl)
* [GetItemNameByUrl](impl.urlutil#getitemnamebyurl)
* [GetParentItemByUrl](impl.urlutil#getparentitembyurl)
* [GetPathByUrl](impl.urlutil#getpathbyurl)
* [GetRequestHost](impl.urlutil#getrequesthost)
* [WriteHref](impl.urlutil#writehref)
* [removeQueryAndLastSlash](impl.urlutil#removequeryandlastslash)

---

## Methods

<a id="createurl"></a>

### `<Static>` CreateUrl

▸ **CreateUrl**(request: *[DavRequest](extensibility.davrequest)*, href: *`string`*, fullUri: *`boolean`*): `string`

*Defined in Impl.module/Util/UrlUtil.ts:50*

**Parameters:**

| Param | Type |
| ------ | ------ |
| request | [DavRequest](extensibility.davrequest) |
| href | `string` |
| fullUri | `boolean` |

**Returns:** `string`

___
<a id="getitembyurl"></a>

### `<Static>` GetItemByUrl

▸ **GetItemByUrl**(context: *[DavContextBase](davcontextbase)*, url: *`string`*): [IHierarchyItem](ihierarchyitem)

*Defined in Impl.module/Util/UrlUtil.ts:46*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| url | `string` |

**Returns:** [IHierarchyItem](ihierarchyitem)

___
<a id="getitemnamebyurl"></a>

### `<Static>` GetItemNameByUrl

▸ **GetItemNameByUrl**(context: *[DavContextBase](davcontextbase)*, url: *`string`*): `string`

*Defined in Impl.module/Util/UrlUtil.ts:21*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| url | `string` |

**Returns:** `string`

___
<a id="getparentitembyurl"></a>

### `<Static>` GetParentItemByUrl

▸ **GetParentItemByUrl**(context: *[DavContextBase](davcontextbase)*, url: *`string`*): [IItemCollection](iitemcollection)

*Defined in Impl.module/Util/UrlUtil.ts:13*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| url | `string` |

**Returns:** [IItemCollection](iitemcollection)

___
<a id="getpathbyurl"></a>

### `<Static>` GetPathByUrl

▸ **GetPathByUrl**(context: *[DavContextBase](davcontextbase)*, url: *`string`*): `string`

*Defined in Impl.module/Util/UrlUtil.ts:27*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](davcontextbase) |
| url | `string` |

**Returns:** `string`

___
<a id="getrequesthost"></a>

### `<Static>` GetRequestHost

▸ **GetRequestHost**(request: *[DavRequest](extensibility.davrequest)*): `string`

*Defined in Impl.module/Util/UrlUtil.ts:71*

**Parameters:**

| Param | Type |
| ------ | ------ |
| request | [DavRequest](extensibility.davrequest) |

**Returns:** `string`

___
<a id="writehref"></a>

### `<Static>` WriteHref

▸ **WriteHref**(w: *`any`*, request: *[DavRequest](extensibility.davrequest)*, itemPath: *`string`*, fullUri: *`boolean`*): `void`

*Defined in Impl.module/Util/UrlUtil.ts:57*

**Parameters:**

| Param | Type |
| ------ | ------ |
| w | `any` |
| request | [DavRequest](extensibility.davrequest) |
| itemPath | `string` |
| fullUri | `boolean` |

**Returns:** `void`

___
<a id="removequeryandlastslash"></a>

### `<Static>` removeQueryAndLastSlash

▸ **removeQueryAndLastSlash**(url: *`string`*): `string`

*Defined in Impl.module/Util/UrlUtil.ts:62*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |

**Returns:** `string`

___

