[ithit.webdav.server](../wiki) > [Impl](impl) > [MultistatusResponse](impl.multistatusresponse)

# Class: MultistatusResponse

## Hierarchy

**MultistatusResponse**

## Index

### Accessors

* [ResponseDescription](impl.multistatusresponse#responsedescription)
* [Responses](impl.multistatusresponse#responses)

### Methods

* [AddResponse](impl.multistatusresponse#addresponse)
* [AddResponses](impl.multistatusresponse#addresponses)

---

## Accessors

<a id="responsedescription"></a>

###  ResponseDescription

getResponseDescription(): `string`setResponseDescription(value: *`string`*): `void`

*Defined in Impl.module/Multistatus/MultistatusResponse.ts:100*

**Returns:** `string`

*Defined in Impl.module/Multistatus/MultistatusResponse.ts:103*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="responses"></a>

###  Responses

getResponses(): [ResponseBase](impl.responsebase)[]

*Defined in Impl.module/Multistatus/MultistatusResponse.ts:96*

**Returns:** [ResponseBase](impl.responsebase)[]

___

## Methods

<a id="addresponse"></a>

###  AddResponse

▸ **AddResponse**(path: *`string`*, code: * [DavStatus](davstatus) &#124; `null`*, href?: *`string`*, responseDescription?: *`string`*, property: * [PropertyValue](propertyvalue) &#124; `null`*, exception: * [DavException](davexception) &#124; `null`*): `void`

*Defined in Impl.module/Multistatus/MultistatusResponse.ts:24*

Adds new responses to the private collection in this class.

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| path | `string` | - |
| code |  [DavStatus](davstatus) &#124; `null`| - |
| `Default value` href | `string` | &quot;&quot; |
| `Default value` responseDescription | `string` | &quot;&quot; |
| property |  [PropertyValue](propertyvalue) &#124; `null`| - |
| exception |  [DavException](davexception) &#124; `null`| - |

**Returns:** `void`

___
<a id="addresponses"></a>

###  AddResponses

▸ **AddResponses**(responses: *[ResponseBase](impl.responsebase)[]*): `void`

*Defined in Impl.module/Multistatus/MultistatusResponse.ts:15*

**Parameters:**

| Param | Type |
| ------ | ------ |
| responses | [ResponseBase](impl.responsebase)[] |

**Returns:** `void`

___

