[ithit.webdav.server](Home) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)

# Class: DavRequest


Represents an incoming HTTP request.



 *__remarks__*: 


 


 
 *__param__*: [clientLockTokens](ITHit.WebDAV.Server.Extensibility.DavRequest#clientlocktokens) property provides access to the lock tokens send by WebDAV client. Before modifying locked WebDAV Class 2 server items you must check if client provided necessary lock token.
 


 
 *__param__*: Usually you do not have to implement this class if you host your server in ASP.NET/IIS or in HttpListener as there are overloaded constructors of [DavContextBase](ITHit.WebDAV.Server.DavContextBase) optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can derive your class from this class if you host your server in any other environment and pass it to [DavContextBase](ITHit.WebDAV.Server.DavContextBase) constructor.
 


## Hierarchy

 `IncomingMessage`

**↳ DavRequest**

## Implements

* `ReadableStream`

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Extensibility.DavRequest#constructor)

### Properties

* [body](ITHit.WebDAV.Server.Extensibility.DavRequest#body)
* [connection](ITHit.WebDAV.Server.Extensibility.DavRequest#connection)
* [headers](ITHit.WebDAV.Server.Extensibility.DavRequest#headers)
* [httpVersion](ITHit.WebDAV.Server.Extensibility.DavRequest#httpversion)
* [httpVersionMajor](ITHit.WebDAV.Server.Extensibility.DavRequest#httpversionmajor)
* [httpVersionMinor](ITHit.WebDAV.Server.Extensibility.DavRequest#httpversionminor)
* [method](ITHit.WebDAV.Server.Extensibility.DavRequest#method)
* [protocol](ITHit.WebDAV.Server.Extensibility.DavRequest#protocol)
* [rawHeaders](ITHit.WebDAV.Server.Extensibility.DavRequest#rawheaders)
* [rawTrailers](ITHit.WebDAV.Server.Extensibility.DavRequest#rawtrailers)
* [readable](ITHit.WebDAV.Server.Extensibility.DavRequest#readable)
* [readableHighWaterMark](ITHit.WebDAV.Server.Extensibility.DavRequest#readablehighwatermark)
* [readableLength](ITHit.WebDAV.Server.Extensibility.DavRequest#readablelength)
* [socket](ITHit.WebDAV.Server.Extensibility.DavRequest#socket)
* [statusCode](ITHit.WebDAV.Server.Extensibility.DavRequest#statuscode)
* [statusMessage](ITHit.WebDAV.Server.Extensibility.DavRequest#statusmessage)
* [trailers](ITHit.WebDAV.Server.Extensibility.DavRequest#trailers)
* [url](ITHit.WebDAV.Server.Extensibility.DavRequest#url)
* [defaultMaxListeners](ITHit.WebDAV.Server.Extensibility.DavRequest#defaultmaxlisteners)

### Accessors

* [applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath)
* [clientLockTokens](ITHit.WebDAV.Server.Extensibility.DavRequest#clientlocktokens)
* [httpMethod](ITHit.WebDAV.Server.Extensibility.DavRequest#httpmethod)
* [parsedUrl](ITHit.WebDAV.Server.Extensibility.DavRequest#parsedurl)
* [rawUrl](ITHit.WebDAV.Server.Extensibility.DavRequest#rawurl)
* [urlPrefix](ITHit.WebDAV.Server.Extensibility.DavRequest#urlprefix)
* [userAgent](ITHit.WebDAV.Server.Extensibility.DavRequest#useragent)

### Methods

* [__@asyncIterator](ITHit.WebDAV.Server.Extensibility.DavRequest#___asynciterator)
* [_destroy](ITHit.WebDAV.Server.Extensibility.DavRequest#_destroy)
* [_read](ITHit.WebDAV.Server.Extensibility.DavRequest#_read)
* [addListener](ITHit.WebDAV.Server.Extensibility.DavRequest#addlistener)
* [destroy](ITHit.WebDAV.Server.Extensibility.DavRequest#destroy)
* [emit](ITHit.WebDAV.Server.Extensibility.DavRequest#emit)
* [eventNames](ITHit.WebDAV.Server.Extensibility.DavRequest#eventnames)
* [getContentRange](ITHit.WebDAV.Server.Extensibility.DavRequest#getcontentrange)
* [getDepth](ITHit.WebDAV.Server.Extensibility.DavRequest#getdepth)
* [getDestination](ITHit.WebDAV.Server.Extensibility.DavRequest#getdestination)
* [getHeaderValue](ITHit.WebDAV.Server.Extensibility.DavRequest#getheadervalue)
* [getMaxListeners](ITHit.WebDAV.Server.Extensibility.DavRequest#getmaxlisteners)
* [getOverwrite](ITHit.WebDAV.Server.Extensibility.DavRequest#getoverwrite)
* [getRange](ITHit.WebDAV.Server.Extensibility.DavRequest#getrange)
* [getXmlContent](ITHit.WebDAV.Server.Extensibility.DavRequest#getxmlcontent)
* [isPaused](ITHit.WebDAV.Server.Extensibility.DavRequest#ispaused)
* [listenerCount](ITHit.WebDAV.Server.Extensibility.DavRequest#listenercount)
* [listeners](ITHit.WebDAV.Server.Extensibility.DavRequest#listeners)
* [off](ITHit.WebDAV.Server.Extensibility.DavRequest#off)
* [on](ITHit.WebDAV.Server.Extensibility.DavRequest#on)
* [once](ITHit.WebDAV.Server.Extensibility.DavRequest#once)
* [pause](ITHit.WebDAV.Server.Extensibility.DavRequest#pause)
* [pipe](ITHit.WebDAV.Server.Extensibility.DavRequest#pipe)
* [prependListener](ITHit.WebDAV.Server.Extensibility.DavRequest#prependlistener)
* [prependOnceListener](ITHit.WebDAV.Server.Extensibility.DavRequest#prependoncelistener)
* [push](ITHit.WebDAV.Server.Extensibility.DavRequest#push)
* [rawListeners](ITHit.WebDAV.Server.Extensibility.DavRequest#rawlisteners)
* [read](ITHit.WebDAV.Server.Extensibility.DavRequest#read)
* [removeAllListeners](ITHit.WebDAV.Server.Extensibility.DavRequest#removealllisteners)
* [removeListener](ITHit.WebDAV.Server.Extensibility.DavRequest#removelistener)
* [resume](ITHit.WebDAV.Server.Extensibility.DavRequest#resume)
* [setEncoding](ITHit.WebDAV.Server.Extensibility.DavRequest#setencoding)
* [setMaxListeners](ITHit.WebDAV.Server.Extensibility.DavRequest#setmaxlisteners)
* [setTimeout](ITHit.WebDAV.Server.Extensibility.DavRequest#settimeout)
* [trimToken](ITHit.WebDAV.Server.Extensibility.DavRequest#trimtoken)
* [unpipe](ITHit.WebDAV.Server.Extensibility.DavRequest#unpipe)
* [unshift](ITHit.WebDAV.Server.Extensibility.DavRequest#unshift)
* [wrap](ITHit.WebDAV.Server.Extensibility.DavRequest#wrap)
* [listenerCount](ITHit.WebDAV.Server.Extensibility.DavRequest#listenercount-1)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavRequest**(socket: *`Socket`*): [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)

*Inherited from IncomingMessage.__constructor*

*Overrides Readable.__constructor*

*Defined in node_modules/@types/node/index.d.ts:1247*

**Parameters:**

| Name | Type |
| ------ | ------ |
| socket | `Socket` |

**Returns:** [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)

___

## Properties

<a id="body"></a>

###  body

**● body**: *`Buffer`*

*Defined in Extensibility/DavRequest.ts:123*

___
<a id="connection"></a>

###  connection

**● connection**: *`Socket`*

*Inherited from IncomingMessage.connection*

*Defined in node_modules/@types/node/index.d.ts:1253*

___
<a id="headers"></a>

###  headers

**● headers**: *`IncomingHttpHeaders`*

*Inherited from IncomingMessage.headers*

*Defined in node_modules/@types/node/index.d.ts:1254*

___
<a id="httpversion"></a>

###  httpVersion

**● httpVersion**: *`string`*

*Inherited from IncomingMessage.httpVersion*

*Defined in node_modules/@types/node/index.d.ts:1250*

___
<a id="httpversionmajor"></a>

###  httpVersionMajor

**● httpVersionMajor**: *`number`*

*Inherited from IncomingMessage.httpVersionMajor*

*Defined in node_modules/@types/node/index.d.ts:1251*

___
<a id="httpversionminor"></a>

###  httpVersionMinor

**● httpVersionMinor**: *`number`*

*Inherited from IncomingMessage.httpVersionMinor*

*Defined in node_modules/@types/node/index.d.ts:1252*

___
<a id="method"></a>

### `<Optional>` method

**● method**: * `undefined` &#124; `string`
*

*Inherited from IncomingMessage.method*

*Defined in node_modules/@types/node/index.d.ts:1262*


Only valid for request obtained from http.Server.


___
<a id="protocol"></a>

### `<Optional>` protocol

**● protocol**: * `undefined` &#124; `string`
*

*Defined in Extensibility/DavRequest.ts:125*

___
<a id="rawheaders"></a>

###  rawHeaders

**● rawHeaders**: *`string`[]*

*Inherited from IncomingMessage.rawHeaders*

*Defined in node_modules/@types/node/index.d.ts:1255*

___
<a id="rawtrailers"></a>

###  rawTrailers

**● rawTrailers**: *`string`[]*

*Inherited from IncomingMessage.rawTrailers*

*Defined in node_modules/@types/node/index.d.ts:1257*

___
<a id="readable"></a>

###  readable

**● readable**: *`boolean`*

*Inherited from Readable.readable*

*Defined in node_modules/@types/node/index.d.ts:6495*

___
<a id="readablehighwatermark"></a>

###  readableHighWaterMark

**● readableHighWaterMark**: *`number`*

*Inherited from Readable.readableHighWaterMark*

*Defined in node_modules/@types/node/index.d.ts:6496*

___
<a id="readablelength"></a>

###  readableLength

**● readableLength**: *`number`*

*Inherited from Readable.readableLength*

*Defined in node_modules/@types/node/index.d.ts:6497*

___
<a id="socket"></a>

###  socket

**● socket**: *`Socket`*

*Inherited from IncomingMessage.socket*

*Defined in node_modules/@types/node/index.d.ts:1275*

___
<a id="statuscode"></a>

### `<Optional>` statusCode

**● statusCode**: * `undefined` &#124; `number`
*

*Inherited from IncomingMessage.statusCode*

*Defined in node_modules/@types/node/index.d.ts:1270*


Only valid for response obtained from http.ClientRequest.


___
<a id="statusmessage"></a>

### `<Optional>` statusMessage

**● statusMessage**: * `undefined` &#124; `string`
*

*Inherited from IncomingMessage.statusMessage*

*Defined in node_modules/@types/node/index.d.ts:1274*


Only valid for response obtained from http.ClientRequest.


___
<a id="trailers"></a>

###  trailers

**● trailers**: *`object`*

*Inherited from IncomingMessage.trailers*

*Defined in node_modules/@types/node/index.d.ts:1256*

#### Type declaration

[key: `string`]:  `string` &#124; `undefined`

___
<a id="url"></a>

###  url

**● url**: *`string`*

*Overrides IncomingMessage.url*

*Defined in Extensibility/DavRequest.ts:116*

___
<a id="defaultmaxlisteners"></a>

### `<Static>` defaultMaxListeners

**● defaultMaxListeners**: *`number`*

*Inherited from EventEmitter.defaultMaxListeners*

*Defined in node_modules/@types/node/index.d.ts:1080*

___

## Accessors

<a id="applicationpath"></a>

###  applicationPath

getapplicationPath(): `string`

*Defined in Extensibility/DavRequest.ts:50*


Gets virtual application root path on the server.


 
 *__value__*: The virtual path of the current application.
 



**Returns:** `string`

___
<a id="clientlocktokens"></a>

###  clientLockTokens

getclientLockTokens(): `string`[]

*Defined in Extensibility/DavRequest.ts:81*


Gets a list of lock tokens submitted by client.


 
 *__value__*: StringCollection object containing collection of lock tokens submitted by client.
 



 *__remarks__*: 

ClientLockTokens property provides access to the list of lock tokens submitted by client. These lock tokens were generated during the call to your [ILock.lock](ITHit.WebDAV.Server.Class2.ILock#lock) method implementation, associated with the item and returned to client. When WebDAV client is modifying any server item it sends back to server the list of lock tokens. In your WebDAV server Class 2 implementation before modifying any locked items you must check if WebDAV client provided necessary lock token.
 



**Returns:** `string`[]

___
<a id="httpmethod"></a>

###  httpMethod

gethttpMethod(): `string`

*Defined in Extensibility/DavRequest.ts:58*


Gets the HTTP method specified by the client.


 
 *__value__*: A String that contains the method used in the request.
 



**Returns:** `string`

___
<a id="parsedurl"></a>

###  parsedUrl

getparsedUrl(): `string`

*Defined in Extensibility/DavRequest.ts:118*

**Returns:** `string`

___
<a id="rawurl"></a>

###  rawUrl

getrawUrl(): `string`

*Defined in Extensibility/DavRequest.ts:34*


Gets information about the URL of the current request.


 
 *__value__*: Url, like /somefolder/?query
 



**Returns:** `string`

___
<a id="urlprefix"></a>

###  urlPrefix

geturlPrefix(): `string`

*Defined in Extensibility/DavRequest.ts:42*


Gets concatenated request scheme, host and port, like: [http://www.ithit.com:8080](http://www.ithit.com:8080)


 
 *__value__*: Concatenated scheme, host and port.
 



**Returns:** `string`

___
<a id="useragent"></a>

###  userAgent

getuserAgent(): `string`

*Defined in Extensibility/DavRequest.ts:66*


Gets the User-Agent header.


 
 *__value__*: A string representing User-Agent header.
 



**Returns:** `string`

___

## Methods

<a id="___asynciterator"></a>

###  __@asyncIterator

▸ **__@asyncIterator**(): `AsyncIterableIterator`<`any`>

*Inherited from Readable.[Symbol.asyncIterator]*

*Defined in node_modules/@types/node/index.d.ts:6570*

**Returns:** `AsyncIterableIterator`<`any`>

___
<a id="_destroy"></a>

###  _destroy

▸ **_destroy**(error: * `Error` &#124; `null`*, callback: *`function`*): `void`

*Inherited from Readable._destroy*

*Defined in node_modules/@types/node/index.d.ts:6509*

**Parameters:**

| Name | Type |
| ------ | ------ |
| error |  `Error` &#124; `null`|
| callback | `function` |

**Returns:** `void`

___
<a id="_read"></a>

###  _read

▸ **_read**(size: *`number`*): `void`

*Inherited from Readable._read*

*Defined in node_modules/@types/node/index.d.ts:6499*

**Parameters:**

| Name | Type |
| ------ | ------ |
| size | `number` |

**Returns:** `void`

___
<a id="addlistener"></a>

###  addListener

▸ **addListener**(event: *"close"*, listener: *`function`*): `this`

▸ **addListener**(event: *"data"*, listener: *`function`*): `this`

▸ **addListener**(event: *"end"*, listener: *`function`*): `this`

▸ **addListener**(event: *"readable"*, listener: *`function`*): `this`

▸ **addListener**(event: *"error"*, listener: *`function`*): `this`

▸ **addListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/index.d.ts:6521*


Event emitter The defined events on documents including:

1.  close
2.  data
3.  end
4.  readable
5.  error


**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/index.d.ts:6522*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/index.d.ts:6523*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/index.d.ts:6524*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/index.d.ts:6525*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/index.d.ts:6526*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="destroy"></a>

###  destroy

▸ **destroy**(error?: *[Error](ITHit.WebDAV.Server.DavException#error)*): `void`

*Inherited from IncomingMessage.destroy*

*Overrides Readable.destroy*

*Defined in node_modules/@types/node/index.d.ts:1276*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` error | [Error](ITHit.WebDAV.Server.DavException#error) |

**Returns:** `void`

___
<a id="emit"></a>

###  emit

▸ **emit**(event: *"close"*): `boolean`

▸ **emit**(event: *"data"*, chunk: *`any`*): `boolean`

▸ **emit**(event: *"end"*): `boolean`

▸ **emit**(event: *"readable"*): `boolean`

▸ **emit**(event: *"error"*, err: *`Error`*): `boolean`

▸ **emit**(event: * `string` &#124; `symbol`*, ...args: *`any`[]*): `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/index.d.ts:6528*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/index.d.ts:6529*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| chunk | `any` |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/index.d.ts:6530*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/index.d.ts:6531*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/index.d.ts:6532*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| err | `Error` |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/index.d.ts:6533*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| `Rest` args | `any`[] |

**Returns:** `boolean`

___
<a id="eventnames"></a>

###  eventNames

▸ **eventNames**(): `Array`< `string` &#124; `symbol`>

*Inherited from EventEmitter.eventNames*

*Overrides EventEmitter.eventNames*

*Defined in node_modules/@types/node/index.d.ts:1095*

**Returns:** `Array`< `string` &#124; `symbol`>

___
<a id="getcontentrange"></a>

###  getContentRange

▸ **getContentRange**():  `object` &#124; `null`

*Defined in Extensibility/DavRequest.ts:218*

**Returns:**  `object` &#124; `null`

___
<a id="getdepth"></a>

###  getDepth

▸ **getDepth**(defaultDepth?: *`Depth`*): `Depth`

*Defined in Extensibility/DavRequest.ts:168*

**Parameters:**

| Name | Type | Default value |
| ------ | ------ | ------ |
| `Default value` defaultDepth | `Depth` |  Depth.Infinity |

**Returns:** `Depth`

___
<a id="getdestination"></a>

###  getDestination

▸ **getDestination**(): `string`

*Defined in Extensibility/DavRequest.ts:207*

**Returns:** `string`

___
<a id="getheadervalue"></a>

###  getHeaderValue

▸ **getHeaderValue**(name: *`string`*): `string`

*Defined in Extensibility/DavRequest.ts:128*

**Parameters:**

| Name | Type |
| ------ | ------ |
| name | `string` |

**Returns:** `string`

___
<a id="getmaxlisteners"></a>

###  getMaxListeners

▸ **getMaxListeners**(): `number`

*Inherited from EventEmitter.getMaxListeners*

*Overrides EventEmitter.getMaxListeners*

*Defined in node_modules/@types/node/index.d.ts:1091*

**Returns:** `number`

___
<a id="getoverwrite"></a>

###  getOverwrite

▸ **getOverwrite**(): `boolean`

*Defined in Extensibility/DavRequest.ts:139*

**Returns:** `boolean`

___
<a id="getrange"></a>

###  getRange

▸ **getRange**():  `Range` &#124; `null`

*Defined in Extensibility/DavRequest.ts:189*

**Returns:**  `Range` &#124; `null`

___
<a id="getxmlcontent"></a>

###  getXmlContent

▸ **getXmlContent**(engine: *[DavEngine](ITHit.WebDAV.Server.DavEngine)*):  `Document` &#124; `null`

*Defined in Extensibility/DavRequest.ts:145*

**Parameters:**

| Name | Type |
| ------ | ------ |
| engine | [DavEngine](ITHit.WebDAV.Server.DavEngine) |

**Returns:**  `Document` &#124; `null`

___
<a id="ispaused"></a>

###  isPaused

▸ **isPaused**(): `boolean`

*Inherited from Readable.isPaused*

*Defined in node_modules/@types/node/index.d.ts:6504*

**Returns:** `boolean`

___
<a id="listenercount"></a>

###  listenerCount

▸ **listenerCount**(type: * `string` &#124; `symbol`*): `number`

*Inherited from EventEmitter.listenerCount*

*Overrides EventEmitter.listenerCount*

*Defined in node_modules/@types/node/index.d.ts:1096*

**Parameters:**

| Name | Type |
| ------ | ------ |
| type |  `string` &#124; `symbol`|

**Returns:** `number`

___
<a id="listeners"></a>

###  listeners

▸ **listeners**(event: * `string` &#124; `symbol`*): `Function`[]

*Inherited from EventEmitter.listeners*

*Overrides EventEmitter.listeners*

*Defined in node_modules/@types/node/index.d.ts:1092*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|

**Returns:** `Function`[]

___
<a id="off"></a>

###  off

▸ **off**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from EventEmitter.off*

*Overrides EventEmitter.off*

*Defined in node_modules/@types/node/index.d.ts:1088*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="on"></a>

###  on

▸ **on**(event: *"close"*, listener: *`function`*): `this`

▸ **on**(event: *"data"*, listener: *`function`*): `this`

▸ **on**(event: *"end"*, listener: *`function`*): `this`

▸ **on**(event: *"readable"*, listener: *`function`*): `this`

▸ **on**(event: *"error"*, listener: *`function`*): `this`

▸ **on**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/index.d.ts:6535*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/index.d.ts:6536*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/index.d.ts:6537*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/index.d.ts:6538*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/index.d.ts:6539*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/index.d.ts:6540*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="once"></a>

###  once

▸ **once**(event: *"close"*, listener: *`function`*): `this`

▸ **once**(event: *"data"*, listener: *`function`*): `this`

▸ **once**(event: *"end"*, listener: *`function`*): `this`

▸ **once**(event: *"readable"*, listener: *`function`*): `this`

▸ **once**(event: *"error"*, listener: *`function`*): `this`

▸ **once**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/index.d.ts:6542*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/index.d.ts:6543*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/index.d.ts:6544*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/index.d.ts:6545*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/index.d.ts:6546*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/index.d.ts:6547*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="pause"></a>

###  pause

▸ **pause**(): `this`

*Inherited from Readable.pause*

*Defined in node_modules/@types/node/index.d.ts:6502*

**Returns:** `this`

___
<a id="pipe"></a>

###  pipe

▸ **pipe**<`T`>(destination: *`T`*, options?: * `undefined` &#124; `object`*): `T`

*Inherited from internal.pipe*

*Defined in node_modules/@types/node/index.d.ts:6480*

**Type parameters:**

#### T :  `WritableStream`
**Parameters:**

| Name | Type |
| ------ | ------ |
| destination | `T` |
| `Optional` options |  `undefined` &#124; `object`|

**Returns:** `T`

___
<a id="prependlistener"></a>

###  prependListener

▸ **prependListener**(event: *"close"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"data"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"end"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"readable"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"error"*, listener: *`function`*): `this`

▸ **prependListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/index.d.ts:6549*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/index.d.ts:6550*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/index.d.ts:6551*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/index.d.ts:6552*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/index.d.ts:6553*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/index.d.ts:6554*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="prependoncelistener"></a>

###  prependOnceListener

▸ **prependOnceListener**(event: *"close"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"data"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"end"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"readable"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"error"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/index.d.ts:6556*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/index.d.ts:6557*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/index.d.ts:6558*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/index.d.ts:6559*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/index.d.ts:6560*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/index.d.ts:6561*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="push"></a>

###  push

▸ **push**(chunk: *`any`*, encoding?: * `undefined` &#124; `string`*): `boolean`

*Inherited from Readable.push*

*Defined in node_modules/@types/node/index.d.ts:6508*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` encoding |  `undefined` &#124; `string`|

**Returns:** `boolean`

___
<a id="rawlisteners"></a>

###  rawListeners

▸ **rawListeners**(event: * `string` &#124; `symbol`*): `Function`[]

*Inherited from EventEmitter.rawListeners*

*Overrides EventEmitter.rawListeners*

*Defined in node_modules/@types/node/index.d.ts:1093*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|

**Returns:** `Function`[]

___
<a id="read"></a>

###  read

▸ **read**(size?: * `undefined` &#124; `number`*): `any`

*Inherited from Readable.read*

*Defined in node_modules/@types/node/index.d.ts:6500*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` size |  `undefined` &#124; `number`|

**Returns:** `any`

___
<a id="removealllisteners"></a>

###  removeAllListeners

▸ **removeAllListeners**(event?: * `string` &#124; `symbol`*): `this`

*Inherited from EventEmitter.removeAllListeners*

*Overrides EventEmitter.removeAllListeners*

*Defined in node_modules/@types/node/index.d.ts:1089*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` event |  `string` &#124; `symbol`|

**Returns:** `this`

___
<a id="removelistener"></a>

###  removeListener

▸ **removeListener**(event: *"close"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"data"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"end"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"readable"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"error"*, listener: *`function`*): `this`

▸ **removeListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/index.d.ts:6563*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/index.d.ts:6564*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/index.d.ts:6565*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/index.d.ts:6566*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/index.d.ts:6567*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/index.d.ts:6568*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="resume"></a>

###  resume

▸ **resume**(): `this`

*Inherited from Readable.resume*

*Defined in node_modules/@types/node/index.d.ts:6503*

**Returns:** `this`

___
<a id="setencoding"></a>

###  setEncoding

▸ **setEncoding**(encoding: *`string`*): `this`

*Inherited from Readable.setEncoding*

*Defined in node_modules/@types/node/index.d.ts:6501*

**Parameters:**

| Name | Type |
| ------ | ------ |
| encoding | `string` |

**Returns:** `this`

___
<a id="setmaxlisteners"></a>

###  setMaxListeners

▸ **setMaxListeners**(n: *`number`*): `this`

*Inherited from EventEmitter.setMaxListeners*

*Overrides EventEmitter.setMaxListeners*

*Defined in node_modules/@types/node/index.d.ts:1090*

**Parameters:**

| Name | Type |
| ------ | ------ |
| n | `number` |

**Returns:** `this`

___
<a id="settimeout"></a>

###  setTimeout

▸ **setTimeout**(msecs: *`number`*, callback: *`function`*): `this`

*Inherited from IncomingMessage.setTimeout*

*Defined in node_modules/@types/node/index.d.ts:1258*

**Parameters:**

| Name | Type |
| ------ | ------ |
| msecs | `number` |
| callback | `function` |

**Returns:** `this`

___
<a id="trimtoken"></a>

###  trimToken

▸ **trimToken**(s: *`string`*): `string`

*Defined in Extensibility/DavRequest.ts:232*

**Parameters:**

| Name | Type |
| ------ | ------ |
| s | `string` |

**Returns:** `string`

___
<a id="unpipe"></a>

###  unpipe

▸ **unpipe**(destination?: *`NodeJS.WritableStream`*): `this`

*Inherited from Readable.unpipe*

*Defined in node_modules/@types/node/index.d.ts:6505*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` destination | `NodeJS.WritableStream` |

**Returns:** `this`

___
<a id="unshift"></a>

###  unshift

▸ **unshift**(chunk: *`any`*): `void`

*Inherited from Readable.unshift*

*Defined in node_modules/@types/node/index.d.ts:6506*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `any` |

**Returns:** `void`

___
<a id="wrap"></a>

###  wrap

▸ **wrap**(oldStream: *`ReadableStream`*): `this`

*Inherited from Readable.wrap*

*Defined in node_modules/@types/node/index.d.ts:6507*

**Parameters:**

| Name | Type |
| ------ | ------ |
| oldStream | `ReadableStream` |

**Returns:** `this`

___
<a id="listenercount-1"></a>

### `<Static>` listenerCount

▸ **listenerCount**(emitter: *`EventEmitter`*, event: * `string` &#124; `symbol`*): `number`

*Inherited from EventEmitter.listenerCount*

*Defined in node_modules/@types/node/index.d.ts:1079*



 
 *__deprecated__*: since v4.0.0
 



**Parameters:**

| Name | Type |
| ------ | ------ |
| emitter | `EventEmitter` |
| event |  `string` &#124; `symbol`|

**Returns:** `number`

___

