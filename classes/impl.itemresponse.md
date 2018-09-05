[ithit.webdav.server](../wiki) > [Impl](impl) > [ItemResponse](impl.itemresponse)

# Class: ItemResponse

Status for an items to be included into multistatus response.

## Hierarchy

 [ResponseBase](impl.responsebase)

**↳ ItemResponse**

## Index

### Constructors

* [constructor](impl.itemresponse#constructor)

### Accessors

* [Code](impl.itemresponse#code)
* [Hrefs](impl.itemresponse#hrefs)
* [ItemPath](impl.itemresponse#itempath)
* [ResponseDescription](impl.itemresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemResponse**(itemPath: *`string`*, code: *[DavStatus](davstatus)*, href: *`string`*, responseDescription: *`string`*): [ItemResponse](impl.itemresponse)

*Overrides [ResponseBase](impl.responsebase).[constructor](impl.responsebase#constructor)*

*Defined in Impl.module/Multistatus/ItemResponse.ts:16*

Initializes a new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Path of the item in the hierarchy tree. |
| code | [DavStatus](davstatus) |
| href | `string` |  href to be included in the response. |
| responseDescription | `string` |  description of the response. |

**Returns:** [ItemResponse](impl.itemresponse)

___

## Accessors

<a id="code"></a>

###  Code

getCode(): [DavStatus](davstatus)

*Defined in Impl.module/Multistatus/ItemResponse.ts:48*

Gets the response for the item.

**Returns:** [DavStatus](davstatus)
response for the item

___
<a id="hrefs"></a>

###  Hrefs

getHrefs(): `IList`<`string`>

*Defined in Impl.module/Multistatus/ItemResponse.ts:40*

Hrefs included in the response.

**Returns:** `IList`<`string`>
path of the item.

___
<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Inherited from [ResponseBase](impl.responsebase).[ItemPath](impl.responsebase#itempath)*

*Defined in Impl.module/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](impl.responsebase).[ResponseDescription](impl.responsebase#responsedescription)*

*Defined in Impl.module/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

