[ithit.webdav.server](Home) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)

# Class: DavResponse


Represents HTTP response.



 *__remarks__*: 

You can implement this interface if you host your server in any environment and pass it to [DavContextBase](ITHit.WebDAV.Server.DavContextBase) constructor.
 


## Hierarchy

**DavResponse**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Extensibility.DavResponse#constructor)

### Properties

* [nativeResponce](ITHit.WebDAV.Server.Extensibility.DavResponse#nativeresponce)
* [outputBuffer](ITHit.WebDAV.Server.Extensibility.DavResponse#outputbuffer)

### Accessors

* [contentLength](ITHit.WebDAV.Server.Extensibility.DavResponse#contentlength)
* [contentType](ITHit.WebDAV.Server.Extensibility.DavResponse#contenttype)
* [isClientConnected](ITHit.WebDAV.Server.Extensibility.DavResponse#isclientconnected)
* [statusCode](ITHit.WebDAV.Server.Extensibility.DavResponse#statuscode)
* [statusMessage](ITHit.WebDAV.Server.Extensibility.DavResponse#statusmessage)
* [writable](ITHit.WebDAV.Server.Extensibility.DavResponse#writable)

### Methods

* [addHeader](ITHit.WebDAV.Server.Extensibility.DavResponse#addheader)
* [addToOutputBuffer](ITHit.WebDAV.Server.Extensibility.DavResponse#addtooutputbuffer)
* [end](ITHit.WebDAV.Server.Extensibility.DavResponse#end)
* [setHeader](ITHit.WebDAV.Server.Extensibility.DavResponse#setheader)
* [write](ITHit.WebDAV.Server.Extensibility.DavResponse#write)
* [writeHead](ITHit.WebDAV.Server.Extensibility.DavResponse#writehead)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavResponse**(res: *`ServerResponse`*): [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)

*Defined in Extensibility/DavResponse.ts:86*

**Parameters:**

| Name | Type |
| ------ | ------ |
| res | `ServerResponse` |

**Returns:** [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)

___

## Properties

<a id="nativeresponce"></a>

###  nativeResponce

**● nativeResponce**: *`ServerResponse`*

*Defined in Extensibility/DavResponse.ts:64*

___
<a id="outputbuffer"></a>

###  outputBuffer

**● outputBuffer**: *`string`* = ""

*Defined in Extensibility/DavResponse.ts:62*

___

## Accessors

<a id="contentlength"></a>

###  contentLength

setcontentLength(value: *`number`*): `void`

*Defined in Extensibility/DavResponse.ts:51*


Sets the content length of the output stream.


 
 *__value__*: The value of the response's Content-Length header.
 



**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="contenttype"></a>

###  contentType

setcontentType(value: *`string`*): `void`

*Defined in Extensibility/DavResponse.ts:19*


Sets the HTTP MIME type of the output stream.


 
 *__value__*: The HTTP MIME type of the output stream.
 



**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="isclientconnected"></a>

###  isClientConnected

getisClientConnected(): `boolean`

*Defined in Extensibility/DavResponse.ts:59*


Gets a valus indicating whether client is still connected.



 *__remarks__*: 

Most probably this property will be refreshed only when some data fails to send to client.
 



**Returns:** `boolean`

___
<a id="statuscode"></a>

###  statusCode

getstatusCode(): `number`setstatusCode(value: *`number`*): `void`

*Defined in Extensibility/DavResponse.ts:23*

**Returns:** `number`

*Defined in Extensibility/DavResponse.ts:27*

**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="statusmessage"></a>

###  statusMessage

getstatusMessage(): `string`setstatusMessage(value: *`string`*): `void`

*Defined in Extensibility/DavResponse.ts:39*

**Returns:** `string`

*Defined in Extensibility/DavResponse.ts:43*

**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="writable"></a>

###  writable

getwritable(): `boolean`setwritable(value: *`boolean`*): `void`

*Defined in Extensibility/DavResponse.ts:31*

**Returns:** `boolean`

*Defined in Extensibility/DavResponse.ts:35*

**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `boolean` |

**Returns:** `void`

___

## Methods

<a id="addheader"></a>

###  addHeader

▸ **addHeader**(name: *`string`*, value: *`string`*): `void`

*Defined in Extensibility/DavResponse.ts:100*


Adds the specified header and value to the HTTP headers for this response.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  The name of the HTTP header to set. |
| value | `string` |  The value for the name header. |

**Returns:** `void`

___
<a id="addtooutputbuffer"></a>

###  addToOutputBuffer

▸ **addToOutputBuffer**(chunk: *`string`*): `void`

*Defined in Extensibility/DavResponse.ts:66*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `string` |

**Returns:** `void`

___
<a id="end"></a>

###  end

▸ **end**(cb?: * `undefined` &#124; `function`*): `void`

*Defined in Extensibility/DavResponse.ts:74*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `void`

___
<a id="setheader"></a>

###  setHeader

▸ **setHeader**(name: *`string`*, value: * `number` &#124; `string` &#124; `string`[]*): `void`

*Defined in Extensibility/DavResponse.ts:91*

**Parameters:**

| Name | Type |
| ------ | ------ |
| name | `string` |
| value |  `number` &#124; `string` &#124; `string`[]|

**Returns:** `void`

___
<a id="write"></a>

###  write

▸ **write**(chunk: *`any`*, encoding?: * `undefined` &#124; `string`*, cb?: * `undefined` &#124; `function`*): `boolean`

*Defined in Extensibility/DavResponse.ts:84*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` encoding |  `undefined` &#124; `string`|
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `boolean`

___
<a id="writehead"></a>

###  writeHead

▸ **writeHead**(statusCode: *`number`*, reasonPhrase?: * `undefined` &#124; `string`*, headers?: *`OutgoingHttpHeaders`*): `void`

*Defined in Extensibility/DavResponse.ts:70*

**Parameters:**

| Name | Type |
| ------ | ------ |
| statusCode | `number` |
| `Optional` reasonPhrase |  `undefined` &#124; `string`|
| `Optional` headers | `OutgoingHttpHeaders` |

**Returns:** `void`

___

