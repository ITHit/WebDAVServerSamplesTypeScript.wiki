[ithit.webdav.server](../wiki) > [ResponseBase](responsebase)

# Class: ResponseBase

Base class for responses to be included into multistatus response. Basically it can be either [PropStatResponse](propstatresponse) or [ItemResponse](itemresponse).

## Hierarchy

**ResponseBase**

↳  [ItemExceptionResponse](itemexceptionresponse)

↳  [ItemResponse](itemresponse)

↳  [PropStatResponse](propstatresponse)

## Index

### Constructors

* [constructor](responsebase#constructor)

### Accessors

* [ItemPath](responsebase#itempath)
* [ResponseDescription](responsebase#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ResponseBase**(itemPath: *`string`*, responseDescription: *`string`*): [ResponseBase](responsebase)

*Defined in Impl/Multistatus/ResponseBase.ts:14*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Path to the item. |
| responseDescription | `string` |  Description of the response. |

**Returns:** [ResponseBase](responsebase)

___

## Accessors

<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Defined in Impl/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Defined in Impl/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

