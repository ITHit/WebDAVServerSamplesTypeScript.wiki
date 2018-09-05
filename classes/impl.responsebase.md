[ithit.webdav.server](../wiki) > [Impl](impl) > [ResponseBase](impl.responsebase)

# Class: ResponseBase

Base class for responses to be included into multistatus response. Basically it can be either [PropStatResponse](impl.propstatresponse) or [ItemResponse](impl.itemresponse).

## Hierarchy

**ResponseBase**

↳  [ItemExceptionResponse](impl.itemexceptionresponse)

↳  [ItemResponse](impl.itemresponse)

↳  [PropStatResponse](impl.propstatresponse)

## Index

### Constructors

* [constructor](impl.responsebase#constructor)

### Accessors

* [ItemPath](impl.responsebase#itempath)
* [ResponseDescription](impl.responsebase#responsedescription)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ResponseBase**(itemPath: *`string`*, responseDescription: *`string`*): [ResponseBase](impl.responsebase)

*Defined in Impl.module/Multistatus/ResponseBase.ts:14*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Path to the item. |
| responseDescription | `string` |  Description of the response. |

**Returns:** [ResponseBase](impl.responsebase)

___

## Accessors

<a id="itempath"></a>

###  ItemPath

getItemPath(): `string`

*Defined in Impl.module/Multistatus/ResponseBase.ts:28*

Path of an item this response relates to.

**Returns:** `string`

___
<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`

*Defined in Impl.module/Multistatus/ResponseBase.ts:33*

Description of the response.

**Returns:** `string`

___

