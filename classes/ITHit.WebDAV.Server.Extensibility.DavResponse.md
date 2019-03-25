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

*Defined in Extensibility/DavResponse.ts:87*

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

**set contentLength**(value: *`number`*): `void`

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

**set contentType**(value: *`string`*): `void`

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

**get isClientConnected**(): `boolean`

*Defined in Extensibility/DavResponse.ts:59*


Gets a valus indicating whether client is still connected.



 *__remarks__*: 

Most probably this property will be refreshed only when some data fails to send to client.
 



**Returns:** `boolean`

___
<a id="statuscode"></a>

###  statusCode

**get statusCode**(): `number`

**set statusCode**(value: *`number`*): `void`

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

**get statusMessage**(): `string`

**set statusMessage**(value: *`string`*): `void`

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

**get writable**(): `boolean`

**set writable**(value: *`boolean`*): `void`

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

*Defined in Extensibility/DavResponse.ts:101*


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

▸ **end**(cb?: *`undefined` \| `function`*): `void`

*Defined in Extensibility/DavResponse.ts:74*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` cb | `undefined` \| `function` |

**Returns:** `void`

___
<a id="setheader"></a>

###  setHeader

▸ **setHeader**(name: *`string`*, value: *`number` \| `string` \| `string`[]*): `void`

*Defined in Extensibility/DavResponse.ts:92*

**Parameters:**

| Name | Type |
| ------ | ------ |
| name | `string` |
| value | `number` \| `string` \| `string`[] |

**Returns:** `void`

___
<a id="write"></a>

###  write

▸ **write**(chunk: *`any`*, encoding?: *`undefined` \| `string`*, cb?: *`undefined` \| `function`*): `boolean`

*Defined in Extensibility/DavResponse.ts:85*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` encoding | `undefined` \| `string` |
| `Optional` cb | `undefined` \| `function` |

**Returns:** `boolean`

___
<a id="writehead"></a>

###  writeHead

▸ **writeHead**(statusCode: *`number`*, reasonPhrase?: *`undefined` \| `string`*, headers?: *`OutgoingHttpHeaders`*): `void`

*Defined in Extensibility/DavResponse.ts:70*

**Parameters:**

| Name | Type |
| ------ | ------ |
| statusCode | `number` |
| `Optional` reasonPhrase | `undefined` \| `string` |
| `Optional` headers | `OutgoingHttpHeaders` |

**Returns:** `void`

___

