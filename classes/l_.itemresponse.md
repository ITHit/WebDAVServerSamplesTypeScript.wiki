[ithit.webdav.server](../wiki) > [L:](l_) > [ItemResponse](l_.itemresponse)

# Class: ItemResponse

Status for an items to be included into multistatus response.

## Hierarchy

 [ResponseBase](l_.responsebase)

**↳ ItemResponse**

## Index

### Constructors

* [constructor](l_.itemresponse#constructor)

### Accessors

* [Code](l_.itemresponse#code)
* [Hrefs](l_.itemresponse#hrefs)
* [ItemPath](l_.itemresponse#itempath)
* [ResponseDescription](l_.itemresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemResponse**(itemPath: *`string`*, code: *[DavStatus](l_.davstatus)*, href: *`string`*, responseDescription: *`string`*): [ItemResponse](l_.itemresponse)

*Overrides [ResponseBase](l_.responsebase).[constructor](l_.responsebase#constructor)*

*Defined in Impl/Multistatus/ItemResponse.ts:16*

Initializes a new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Path of the item in the hierarchy tree. |
| code | [DavStatus](l_.davstatus) |
| href | `string` |  href to be included in the response. |
| responseDescription | `string` |  description of the response. |

**Returns:** [ItemResponse](l_.itemresponse)

___

## Accessors

<a id="code"></a>

###  Code

getCode(): [DavStatus](l_.davstatus)

*Defined in Impl/Multistatus/ItemResponse.ts:48*

Gets the response for the item.

**Returns:** [DavStatus](l_.davstatus)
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

*Inherited from [ResponseBase](l_.responsebase).[ItemPath](l_.responsebase#itempath)*

*Defined in Impl/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](l_.responsebase).[ResponseDescription](l_.responsebase#responsedescription)*

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

