[ithit.webdav.server](../wiki) > [Impl](impl) > [PropStatResponse](impl.propstatresponse)

# Class: PropStatResponse

Response that may be present in multistatus response. Describes status of properties relating to the same item.

## Hierarchy

 [ResponseBase](impl.responsebase)

**↳ PropStatResponse**

## Index

### Constructors

* [constructor](impl.propstatresponse#constructor)

### Accessors

* [ItemPath](impl.propstatresponse#itempath)
* [PropStats](impl.propstatresponse#propstats)
* [ResponseDescription](impl.propstatresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropStatResponse**(itemPath: *`string`*, propStats: *`IEnumerable`<[PropStat](impl.propstat)>*, description: *`string`*): [PropStatResponse](impl.propstatresponse)

*Overrides [ResponseBase](impl.responsebase).[constructor](impl.responsebase#constructor)*

*Defined in Impl.module/Multistatus/PropStatResponse.ts:13*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  path to item which contains these properties. |
| propStats | `IEnumerable`<[PropStat](impl.propstat)> |  statuses for different properties related to this item. |
| description | `string` |  description for the response. |

**Returns:** [PropStatResponse](impl.propstatresponse)

___

## Accessors

<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Inherited from [ResponseBase](impl.responsebase).[ItemPath](impl.responsebase#itempath)*

*Defined in Impl.module/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="propstats"></a>

###  PropStats

getPropStats(): `IList`<[PropStat](impl.propstat)>

*Defined in Impl.module/Multistatus/PropStatResponse.ts:35*

Retrieves statuses for properties grouped by item they relate to.

**Returns:** `IList`<[PropStat](impl.propstat)>
statuses for properties.

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](impl.responsebase).[ResponseDescription](impl.responsebase#responsedescription)*

*Defined in Impl.module/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

