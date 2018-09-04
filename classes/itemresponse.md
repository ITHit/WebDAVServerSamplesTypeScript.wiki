[ithit.webdav.server](../wiki) > [ItemResponse](itemresponse)

# Class: ItemResponse

Status for an items to be included into multistatus response.

## Hierarchy

 [ResponseBase](responsebase)

**↳ ItemResponse**

## Index

### Constructors

* [constructor](itemresponse#constructor)

### Accessors

* [Code](itemresponse#code)
* [Hrefs](itemresponse#hrefs)
* [ItemPath](itemresponse#itempath)
* [ResponseDescription](itemresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemResponse**(itemPath: *`string`*, code: *[DavStatus](davstatus)*, href: *`string`*, responseDescription: *`string`*): [ItemResponse](itemresponse)

*Overrides [ResponseBase](responsebase).[constructor](responsebase#constructor)*

*Defined in Impl/Multistatus/ItemResponse.ts:16*

Initializes a new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Path of the item in the hierarchy tree. |
| code | [DavStatus](davstatus) |
| href | `string` |  href to be included in the response. |
| responseDescription | `string` |  description of the response. |

**Returns:** [ItemResponse](itemresponse)

___

## Accessors

<a id="code"></a>

###  Code

getCode(): [DavStatus](davstatus)

*Defined in Impl/Multistatus/ItemResponse.ts:48*

Gets the response for the item.

**Returns:** [DavStatus](davstatus)
response for the item

___
<a id="hrefs"></a>

###  Hrefs

getHrefs(): `IList`<`string`>

*Defined in Impl/Multistatus/ItemResponse.ts:40*

Hrefs included in the response.

**Returns:** `IList`<`string`>
path of the item.

___
<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Inherited from [ResponseBase](responsebase).[ItemPath](responsebase#itempath)*

*Defined in Impl/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](responsebase).[ResponseDescription](responsebase#responsedescription)*

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

