[ithit.webdav.server](../wiki) > [L:](l_) > [ItemExceptionResponse](l_.itemexceptionresponse)

# Class: ItemExceptionResponse

## Hierarchy

 [ResponseBase](l_.responsebase)

**↳ ItemExceptionResponse**

## Index

### Constructors

* [constructor](l_.itemexceptionresponse#constructor)

### Properties

* [Exception](l_.itemexceptionresponse#exception)

### Accessors

* [ItemPath](l_.itemexceptionresponse#itempath)
* [ResponseDescription](l_.itemexceptionresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemExceptionResponse**(itemPath: *`string`*, exception: *[DavException](l_.davexception)*): [ItemExceptionResponse](l_.itemexceptionresponse)

*Overrides [ResponseBase](l_.responsebase).[constructor](l_.responsebase#constructor)*

*Defined in Impl/Multistatus/ItemExceptionResponse.ts:9*

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemPath | `string` |
| exception | [DavException](l_.davexception) |

**Returns:** [ItemExceptionResponse](l_.itemexceptionresponse)

___

## Properties

<a id="exception"></a>

###  Exception

**● Exception**: *[DavException](l_.davexception)*

*Defined in Impl/Multistatus/ItemExceptionResponse.ts:9*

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
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](l_.responsebase).[ResponseDescription](l_.responsebase#responsedescription)*

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

