[ithit.webdav.server](../wiki) > [PropStatResponse](propstatresponse)

# Class: PropStatResponse

Response that may be present in multistatus response. Describes status of properties relating to the same item.

## Hierarchy

 [ResponseBase](responsebase)

**↳ PropStatResponse**

## Index

### Constructors

* [constructor](propstatresponse#constructor)

### Accessors

* [ItemPath](propstatresponse#itempath)
* [PropStats](propstatresponse#propstats)
* [ResponseDescription](propstatresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropStatResponse**(itemPath: *`string`*, propStats: *`IEnumerable`<[PropStat](propstat)>*, description: *`string`*): [PropStatResponse](propstatresponse)

*Overrides [ResponseBase](responsebase).[constructor](responsebase#constructor)*

*Defined in Impl/Multistatus/PropStatResponse.ts:13*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  path to item which contains these properties. |
| propStats | `IEnumerable`<[PropStat](propstat)> |  statuses for different properties related to this item. |
| description | `string` |  description for the response. |

**Returns:** [PropStatResponse](propstatresponse)

___

## Accessors

<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Inherited from [ResponseBase](responsebase).[ItemPath](responsebase#itempath)*

*Defined in Impl/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="propstats"></a>

###  PropStats

getPropStats(): `IList`<[PropStat](propstat)>

*Defined in Impl/Multistatus/PropStatResponse.ts:35*

Retrieves statuses for properties grouped by item they relate to.

**Returns:** `IList`<[PropStat](propstat)>
statuses for properties.

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](responsebase).[ResponseDescription](responsebase#responsedescription)*

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

