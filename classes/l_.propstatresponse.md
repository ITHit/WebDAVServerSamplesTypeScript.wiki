[ithit.webdav.server](../wiki) > [L:](l_) > [PropStatResponse](l_.propstatresponse)

# Class: PropStatResponse

Response that may be present in multistatus response. Describes status of properties relating to the same item.

## Hierarchy

 [ResponseBase](l_.responsebase)

**↳ PropStatResponse**

## Index

### Constructors

* [constructor](l_.propstatresponse#constructor)

### Accessors

* [ItemPath](l_.propstatresponse#itempath)
* [PropStats](l_.propstatresponse#propstats)
* [ResponseDescription](l_.propstatresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropStatResponse**(itemPath: *`string`*, propStats: *`IEnumerable`<[PropStat](l_.propstat)>*, description: *`string`*): [PropStatResponse](l_.propstatresponse)

*Overrides [ResponseBase](l_.responsebase).[constructor](l_.responsebase#constructor)*

*Defined in Impl/Multistatus/PropStatResponse.ts:13*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  path to item which contains these properties. |
| propStats | `IEnumerable`<[PropStat](l_.propstat)> |  statuses for different properties related to this item. |
| description | `string` |  description for the response. |

**Returns:** [PropStatResponse](l_.propstatresponse)

___

## Accessors

<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Inherited from [ResponseBase](l_.responsebase).[ItemPath](l_.responsebase#itempath)*

*Defined in Impl/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="propstats"></a>

###  PropStats

getPropStats(): `IList`<[PropStat](l_.propstat)>

*Defined in Impl/Multistatus/PropStatResponse.ts:35*

Retrieves statuses for properties grouped by item they relate to.

**Returns:** `IList`<[PropStat](l_.propstat)>
statuses for properties.

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](l_.responsebase).[ResponseDescription](l_.responsebase#responsedescription)*

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

