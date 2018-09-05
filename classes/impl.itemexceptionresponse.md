[ithit.webdav.server](../wiki) > [Impl](impl) > [ItemExceptionResponse](impl.itemexceptionresponse)

# Class: ItemExceptionResponse

## Hierarchy

 [ResponseBase](impl.responsebase)

**↳ ItemExceptionResponse**

## Index

### Constructors

* [constructor](impl.itemexceptionresponse#constructor)

### Properties

* [Exception](impl.itemexceptionresponse#exception)

### Accessors

* [ItemPath](impl.itemexceptionresponse#itempath)
* [ResponseDescription](impl.itemexceptionresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemExceptionResponse**(itemPath: *`string`*, exception: *[DavException](davexception)*): [ItemExceptionResponse](impl.itemexceptionresponse)

*Overrides [ResponseBase](impl.responsebase).[constructor](impl.responsebase#constructor)*

*Defined in Impl.module/Multistatus/ItemExceptionResponse.ts:9*

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemPath | `string` |
| exception | [DavException](davexception) |

**Returns:** [ItemExceptionResponse](impl.itemexceptionresponse)

___

## Properties

<a id="exception"></a>

###  Exception

**● Exception**: *[DavException](davexception)*

*Defined in Impl.module/Multistatus/ItemExceptionResponse.ts:9*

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
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](impl.responsebase).[ResponseDescription](impl.responsebase#responsedescription)*

*Defined in Impl.module/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

