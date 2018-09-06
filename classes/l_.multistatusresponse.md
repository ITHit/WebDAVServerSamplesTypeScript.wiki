[ithit.webdav.server](../wiki) > [L:](l_) > [MultistatusResponse](l_.multistatusresponse)

# Class: MultistatusResponse

## Hierarchy

**MultistatusResponse**

## Index

### Accessors

* [ResponseDescription](l_.multistatusresponse#responsedescription)
* [Responses](l_.multistatusresponse#responses)

### Methods

* [AddResponse](l_.multistatusresponse#addresponse)
* [AddResponses](l_.multistatusresponse#addresponses)

---

## Accessors

<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`setResponseDescription(value: *`string`*): `void`

*Defined in Impl/Multistatus/MultistatusResponse.ts:100*

**Returns:** `string`

*Defined in Impl/Multistatus/MultistatusResponse.ts:103*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="responses"></a>

###  Responses

getResponses(): [ResponseBase](l_.responsebase)[]

*Defined in Impl/Multistatus/MultistatusResponse.ts:96*

**Returns:** [ResponseBase](l_.responsebase)[]

___

## Methods

<a id="addresponse"></a>

###  AddResponse

▸ **AddResponse**(path: *`string`*, code: * [DavStatus](l_.davstatus) &#124; `null`*, href?: *`string`*, responseDescription?: *`string`*, property: * [PropertyValue](l_.propertyvalue) &#124; `null`*, exception: * [DavException](l_.davexception) &#124; `null`*): `void`

*Defined in Impl/Multistatus/MultistatusResponse.ts:24*

Adds new responses to the private collection in this class.

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| path | `string` | - |
| code |  [DavStatus](l_.davstatus) &#124; `null`| - |
| `Default value` href | `string` | &quot;&quot; |
| `Default value` responseDescription | `string` | &quot;&quot; |
| property |  [PropertyValue](l_.propertyvalue) &#124; `null`| - |
| exception |  [DavException](l_.davexception) &#124; `null`| - |

**Returns:** `void`

___
<a id="addresponses"></a>

###  AddResponses

▸ **AddResponses**(responses: *[ResponseBase](l_.responsebase)[]*): `void`

*Defined in Impl/Multistatus/MultistatusResponse.ts:15*

**Parameters:**

| Param | Type |
| ------ | ------ |
| responses | [ResponseBase](l_.responsebase)[] |

**Returns:** `void`

___

