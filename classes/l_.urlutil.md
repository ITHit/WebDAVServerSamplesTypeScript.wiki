[ithit.webdav.server](../wiki) > [L:](l_) > [UrlUtil](l_.urlutil)

# Class: UrlUtil

## Hierarchy

**UrlUtil**

## Index

### Methods

* [CreateUrl](l_.urlutil#createurl)
* [GetItemByUrl](l_.urlutil#getitembyurl)
* [GetItemNameByUrl](l_.urlutil#getitemnamebyurl)
* [GetParentItemByUrl](l_.urlutil#getparentitembyurl)
* [GetPathByUrl](l_.urlutil#getpathbyurl)
* [GetRequestHost](l_.urlutil#getrequesthost)
* [WriteHref](l_.urlutil#writehref)
* [removeQueryAndLastSlash](l_.urlutil#removequeryandlastslash)

---

## Methods

<a id="createurl"></a>

### `<Static>` CreateUrl

▸ **CreateUrl**(request: *[DavRequest](l_.davrequest)*, href: *`string`*, fullUri: *`boolean`*): `string`

*Defined in Impl/Util/UrlUtil.ts:58*

**Parameters:**

| Param | Type |
| ------ | ------ |
| request | [DavRequest](l_.davrequest) |
| href | `string` |
| fullUri | `boolean` |

**Returns:** `string`

___
<a id="getitembyurl"></a>

### `<Static>` GetItemByUrl

▸ **GetItemByUrl**(context: *[DavContextBase](l_.davcontextbase)*, url: *`string`*): `Promise`<[IHierarchyItem](l_.ihierarchyitem)>

*Defined in Impl/Util/UrlUtil.ts:54*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| url | `string` |

**Returns:** `Promise`<[IHierarchyItem](l_.ihierarchyitem)>

___
<a id="getitemnamebyurl"></a>

### `<Static>` GetItemNameByUrl

▸ **GetItemNameByUrl**(context: *[DavContextBase](l_.davcontextbase)*, url: *`string`*): `string`

*Defined in Impl/Util/UrlUtil.ts:20*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| url | `string` |

**Returns:** `string`

___
<a id="getparentitembyurl"></a>

### `<Static>` GetParentItemByUrl

▸ **GetParentItemByUrl**(context: *[DavContextBase](l_.davcontextbase)*, url: *`string`*): `Promise`<[IItemCollection](l_.iitemcollection)>

*Defined in Impl/Util/UrlUtil.ts:12*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| url | `string` |

**Returns:** `Promise`<[IItemCollection](l_.iitemcollection)>

___
<a id="getpathbyurl"></a>

### `<Static>` GetPathByUrl

▸ **GetPathByUrl**(context: *[DavContextBase](l_.davcontextbase)*, url: *`string`*): `string`

*Defined in Impl/Util/UrlUtil.ts:26*

**Parameters:**

| Param | Type |
| ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |
| url | `string` |

**Returns:** `string`

___
<a id="getrequesthost"></a>

### `<Static>` GetRequestHost

▸ **GetRequestHost**(request: *[DavRequest](l_.davrequest)*): `string`

*Defined in Impl/Util/UrlUtil.ts:78*

**Parameters:**

| Param | Type |
| ------ | ------ |
| request | [DavRequest](l_.davrequest) |

**Returns:** `string`

___
<a id="writehref"></a>

### `<Static>` WriteHref

▸ **WriteHref**(w: *`any`*, request: *[DavRequest](l_.davrequest)*, itemPath: *`string`*, fullUri: *`boolean`*): `void`

*Defined in Impl/Util/UrlUtil.ts:64*

**Parameters:**

| Param | Type |
| ------ | ------ |
| w | `any` |
| request | [DavRequest](l_.davrequest) |
| itemPath | `string` |
| fullUri | `boolean` |

**Returns:** `void`

___
<a id="removequeryandlastslash"></a>

### `<Static>` removeQueryAndLastSlash

▸ **removeQueryAndLastSlash**(url: *`string`*): `string`

*Defined in Impl/Util/UrlUtil.ts:69*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |

**Returns:** `string`

___

