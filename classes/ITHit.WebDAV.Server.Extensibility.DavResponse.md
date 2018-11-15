[ithit.webdav.server](Home) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)

# Class: DavResponse


Represents HTTP response.



 *__remarks__*: 

Usually you do not have to implement this interfaces if you host your server in ASP.NET/IIS or in HttpListener as [DavContextBase](ITHit.WebDAV.Server.DavContextBase) provides overloaded constructors optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can implement this interface if you host your server in any other environment and pass it to [DavContextBase](ITHit.WebDAV.Server.DavContextBase) constructor.
 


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

*Defined in Extensibility/DavResponse.ts:89*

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

*Defined in Extensibility/DavResponse.ts:67*

___
<a id="outputbuffer"></a>

###  outputBuffer

**● outputBuffer**: *`string`* = ""

*Defined in Extensibility/DavResponse.ts:65*

___

## Accessors

<a id="contentlength"></a>

###  contentLength

setcontentLength(value: *`number`*): `void`

*Defined in Extensibility/DavResponse.ts:54*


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

*Defined in Extensibility/DavResponse.ts:22*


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

*Defined in Extensibility/DavResponse.ts:62*


Gets a valus indicating whether client is still connected.



 *__remarks__*: 

Most probably this property will be refreshed only when some data fails to send to client.
 



**Returns:** `boolean`

___
<a id="statuscode"></a>

###  statusCode

getstatusCode(): `number`setstatusCode(value: *`number`*): `void`

*Defined in Extensibility/DavResponse.ts:26*

**Returns:** `number`

*Defined in Extensibility/DavResponse.ts:30*

**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `void`

___
<a id="statusmessage"></a>

###  statusMessage

getstatusMessage(): `string`setstatusMessage(value: *`string`*): `void`

*Defined in Extensibility/DavResponse.ts:42*

**Returns:** `string`

*Defined in Extensibility/DavResponse.ts:46*

**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___
<a id="writable"></a>

###  writable

getwritable(): `boolean`setwritable(value: *`boolean`*): `void`

*Defined in Extensibility/DavResponse.ts:34*

**Returns:** `boolean`

*Defined in Extensibility/DavResponse.ts:38*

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

*Defined in Extensibility/DavResponse.ts:103*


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

*Defined in Extensibility/DavResponse.ts:69*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `string` |

**Returns:** `void`

___
<a id="end"></a>

###  end

▸ **end**(cb?: * `undefined` &#124; `function`*): `void`

*Defined in Extensibility/DavResponse.ts:77*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `void`

___
<a id="setheader"></a>

###  setHeader

▸ **setHeader**(name: *`string`*, value: * `number` &#124; `string` &#124; `string`[]*): `void`

*Defined in Extensibility/DavResponse.ts:94*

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

*Defined in Extensibility/DavResponse.ts:87*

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

*Defined in Extensibility/DavResponse.ts:73*

**Parameters:**

| Name | Type |
| ------ | ------ |
| statusCode | `number` |
| `Optional` reasonPhrase |  `undefined` &#124; `string`|
| `Optional` headers | `OutgoingHttpHeaders` |

**Returns:** `void`

___

