[ithit.webdav.server](../wiki) > [L:](l_) > [ResponseBase](l_.responsebase)

# Class: ResponseBase

Base class for responses to be included into multistatus response. Basically it can be either [PropStatResponse](l_.propstatresponse) or [ItemResponse](l_.itemresponse).

## Hierarchy

**ResponseBase**

↳  [ItemExceptionResponse](l_.itemexceptionresponse)

↳  [ItemResponse](l_.itemresponse)

↳  [PropStatResponse](l_.propstatresponse)

## Index

### Constructors

* [constructor](l_.responsebase#constructor)

### Accessors

* [ItemPath](l_.responsebase#itempath)
* [ResponseDescription](l_.responsebase#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ResponseBase**(itemPath: *`string`*, responseDescription: *`string`*): [ResponseBase](l_.responsebase)

*Defined in Impl/Multistatus/ResponseBase.ts:14*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Path to the item. |
| responseDescription | `string` |  Description of the response. |

**Returns:** [ResponseBase](l_.responsebase)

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

