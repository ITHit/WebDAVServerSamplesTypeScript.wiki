[ithit.webdav.server](../wiki) > [ItemExceptionResponse](itemexceptionresponse)

# Class: ItemExceptionResponse

## Hierarchy

 [ResponseBase](responsebase)

**↳ ItemExceptionResponse**

## Index

### Constructors

* [constructor](itemexceptionresponse#constructor)

### Properties

* [Exception](itemexceptionresponse#exception)

### Accessors

* [ItemPath](itemexceptionresponse#itempath)
* [ResponseDescription](itemexceptionresponse#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemExceptionResponse**(itemPath: *`string`*, exception: *[DavException](davexception)*): [ItemExceptionResponse](itemexceptionresponse)

*Overrides [ResponseBase](responsebase).[constructor](responsebase#constructor)*

*Defined in Impl/Multistatus/ItemExceptionResponse.ts:9*

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemPath | `string` |
| exception | [DavException](davexception) |

**Returns:** [ItemExceptionResponse](itemexceptionresponse)

___

## Properties

<a id="exception"></a>

###  Exception

**● Exception**: *[DavException](davexception)*

*Defined in Impl/Multistatus/ItemExceptionResponse.ts:9*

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
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Inherited from [ResponseBase](responsebase).[ResponseDescription](responsebase#responsedescription)*

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

