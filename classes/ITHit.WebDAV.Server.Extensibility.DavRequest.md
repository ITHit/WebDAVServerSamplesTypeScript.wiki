[ithit.webdav.server](Home) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)

# Class: DavRequest


Represents an incoming HTTP request.



 *__remarks__*: 


 


 
 *__param__*: [clientLockTokens](ITHit.WebDAV.Server.Extensibility.DavRequest#clientlocktokens) property provides access to the lock tokens send by WebDAV client. Before modifying locked WebDAV Class 2 server items you must check if client provided necessary lock token.
 


 
 *__param__*: You can derive your class from this class if you host your server in any environment and pass it to [DavContextBase](ITHit.WebDAV.Server.DavContextBase) constructor.
 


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

*Defined in node_modules/@types/node/http.d.ts:176*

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

*Defined in Extensibility/DavRequest.ts:120*

___
<a id="connection"></a>

###  connection

**● connection**: *`Socket`*

*Inherited from IncomingMessage.connection*

*Defined in node_modules/@types/node/http.d.ts:182*

___
<a id="headers"></a>

###  headers

**● headers**: *`IncomingHttpHeaders`*

*Inherited from IncomingMessage.headers*

*Defined in node_modules/@types/node/http.d.ts:183*

___
<a id="httpversion"></a>

###  httpVersion

**● httpVersion**: *`string`*

*Inherited from IncomingMessage.httpVersion*

*Defined in node_modules/@types/node/http.d.ts:179*

___
<a id="httpversionmajor"></a>

###  httpVersionMajor

**● httpVersionMajor**: *`number`*

*Inherited from IncomingMessage.httpVersionMajor*

*Defined in node_modules/@types/node/http.d.ts:180*

___
<a id="httpversionminor"></a>

###  httpVersionMinor

**● httpVersionMinor**: *`number`*

*Inherited from IncomingMessage.httpVersionMinor*

*Defined in node_modules/@types/node/http.d.ts:181*

___
<a id="method"></a>

### `<Optional>` method

**● method**: *`undefined` \| `string`*

*Inherited from IncomingMessage.method*

*Defined in node_modules/@types/node/http.d.ts:191*


Only valid for request obtained from http.Server.


___
<a id="protocol"></a>

### `<Optional>` protocol

**● protocol**: *`undefined` \| `string`*

*Defined in Extensibility/DavRequest.ts:122*

___
<a id="rawheaders"></a>

###  rawHeaders

**● rawHeaders**: *`string`[]*

*Inherited from IncomingMessage.rawHeaders*

*Defined in node_modules/@types/node/http.d.ts:184*

___
<a id="rawtrailers"></a>

###  rawTrailers

**● rawTrailers**: *`string`[]*

*Inherited from IncomingMessage.rawTrailers*

*Defined in node_modules/@types/node/http.d.ts:186*

___
<a id="readable"></a>

###  readable

**● readable**: *`boolean`*

*Inherited from Readable.readable*

*Defined in node_modules/@types/node/stream.d.ts:21*

___
<a id="readablehighwatermark"></a>

###  readableHighWaterMark

**● readableHighWaterMark**: *`number`*

*Inherited from Readable.readableHighWaterMark*

*Defined in node_modules/@types/node/stream.d.ts:22*

___
<a id="readablelength"></a>

###  readableLength

**● readableLength**: *`number`*

*Inherited from Readable.readableLength*

*Defined in node_modules/@types/node/stream.d.ts:23*

___
<a id="socket"></a>

###  socket

**● socket**: *`Socket`*

*Inherited from IncomingMessage.socket*

*Defined in node_modules/@types/node/http.d.ts:204*

___
<a id="statuscode"></a>

### `<Optional>` statusCode

**● statusCode**: *`undefined` \| `number`*

*Inherited from IncomingMessage.statusCode*

*Defined in node_modules/@types/node/http.d.ts:199*


Only valid for response obtained from http.ClientRequest.


___
<a id="statusmessage"></a>

### `<Optional>` statusMessage

**● statusMessage**: *`undefined` \| `string`*

*Inherited from IncomingMessage.statusMessage*

*Defined in node_modules/@types/node/http.d.ts:203*


Only valid for response obtained from http.ClientRequest.


___
<a id="trailers"></a>

###  trailers

**● trailers**: *`object`*

*Inherited from IncomingMessage.trailers*

*Defined in node_modules/@types/node/http.d.ts:185*

#### Type declaration

[key: `string`]: `string` \| `undefined`

___
<a id="url"></a>

###  url

**● url**: *`string`*

*Overrides IncomingMessage.url*

*Defined in Extensibility/DavRequest.ts:113*

___
<a id="defaultmaxlisteners"></a>

### `<Static>` defaultMaxListeners

**● defaultMaxListeners**: *`number`*

*Inherited from EventEmitter.defaultMaxListeners*

*Defined in node_modules/@types/node/events.d.ts:8*

___

## Accessors

<a id="applicationpath"></a>

###  applicationPath

**get applicationPath**(): `string`

*Defined in Extensibility/DavRequest.ts:47*


Gets virtual application root path on the server.


 
 *__value__*: The virtual path of the current application.
 



**Returns:** `string`

___
<a id="clientlocktokens"></a>

###  clientLockTokens

**get clientLockTokens**(): `string`[]

*Defined in Extensibility/DavRequest.ts:78*


Gets a list of lock tokens submitted by client.


 
 *__value__*: StringCollection object containing collection of lock tokens submitted by client.
 



 *__remarks__*: 

ClientLockTokens property provides access to the list of lock tokens submitted by client. These lock tokens were generated during the call to your [ILock.lock](ITHit.WebDAV.Server.Class2.ILock#lock) method implementation, associated with the item and returned to client. When WebDAV client is modifying any server item it sends back to server the list of lock tokens. In your WebDAV server Class 2 implementation before modifying any locked items you must check if WebDAV client provided necessary lock token.
 



**Returns:** `string`[]

___
<a id="httpmethod"></a>

###  httpMethod

**get httpMethod**(): `string`

*Defined in Extensibility/DavRequest.ts:55*


Gets the HTTP method specified by the client.


 
 *__value__*: A String that contains the method used in the request.
 



**Returns:** `string`

___
<a id="parsedurl"></a>

###  parsedUrl

**get parsedUrl**(): `string`

*Defined in Extensibility/DavRequest.ts:115*

**Returns:** `string`

___
<a id="rawurl"></a>

###  rawUrl

**get rawUrl**(): `string`

*Defined in Extensibility/DavRequest.ts:31*


Gets information about the URL of the current request.


 
 *__value__*: Url, like /somefolder/?query
 



**Returns:** `string`

___
<a id="urlprefix"></a>

###  urlPrefix

**get urlPrefix**(): `string`

*Defined in Extensibility/DavRequest.ts:39*


Gets concatenated request scheme, host and port, like: [http://www.ithit.com:8080](http://www.ithit.com:8080)


 
 *__value__*: Concatenated scheme, host and port.
 



**Returns:** `string`

___
<a id="useragent"></a>

###  userAgent

**get userAgent**(): `string`

*Defined in Extensibility/DavRequest.ts:63*


Gets the User-Agent header.


 
 *__value__*: A string representing User-Agent header.
 



**Returns:** `string`

___

## Methods

<a id="___asynciterator"></a>

###  __@asyncIterator

▸ **__@asyncIterator**(): `AsyncIterableIterator`<`any`>

*Inherited from Readable.[Symbol.asyncIterator]*

*Defined in node_modules/@types/node/stream.d.ts:96*

**Returns:** `AsyncIterableIterator`<`any`>

___
<a id="_destroy"></a>

###  _destroy

▸ **_destroy**(error: *`Error` \| `null`*, callback: *`function`*): `void`

*Inherited from Readable._destroy*

*Defined in node_modules/@types/node/stream.d.ts:35*

**Parameters:**

| Name | Type |
| ------ | ------ |
| error | `Error` \| `null` |
| callback | `function` |

**Returns:** `void`

___
<a id="_read"></a>

###  _read

▸ **_read**(size: *`number`*): `void`

*Inherited from Readable._read*

*Defined in node_modules/@types/node/stream.d.ts:25*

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

▸ **addListener**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/stream.d.ts:47*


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

*Defined in node_modules/@types/node/stream.d.ts:48*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/stream.d.ts:49*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/stream.d.ts:50*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/stream.d.ts:51*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_modules/@types/node/stream.d.ts:52*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
| listener | `function` |

**Returns:** `this`

___
<a id="destroy"></a>

###  destroy

▸ **destroy**(error?: *[Error](ITHit.WebDAV.Server.DavException#error)*): `void`

*Inherited from IncomingMessage.destroy*

*Overrides Readable.destroy*

*Defined in node_modules/@types/node/http.d.ts:205*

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

▸ **emit**(event: *`string` \| `symbol`*, ...args: *`any`[]*): `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/stream.d.ts:54*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/stream.d.ts:55*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| chunk | `any` |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/stream.d.ts:56*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/stream.d.ts:57*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/stream.d.ts:58*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| err | `Error` |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_modules/@types/node/stream.d.ts:59*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
| `Rest` args | `any`[] |

**Returns:** `boolean`

___
<a id="eventnames"></a>

###  eventNames

▸ **eventNames**(): `Array`<`string` \| `symbol`>

*Inherited from EventEmitter.eventNames*

*Overrides EventEmitter.eventNames*

*Defined in node_modules/@types/node/events.d.ts:23*

**Returns:** `Array`<`string` \| `symbol`>

___
<a id="getcontentrange"></a>

###  getContentRange

▸ **getContentRange**(): `object` \| `null`

*Defined in Extensibility/DavRequest.ts:215*

**Returns:** `object` \| `null`

___
<a id="getdepth"></a>

###  getDepth

▸ **getDepth**(defaultDepth?: *`Depth`*): `Depth`

*Defined in Extensibility/DavRequest.ts:165*

**Parameters:**

| Name | Type | Default value |
| ------ | ------ | ------ |
| `Default value` defaultDepth | `Depth` |  Depth.Infinity |

**Returns:** `Depth`

___
<a id="getdestination"></a>

###  getDestination

▸ **getDestination**(): `string`

*Defined in Extensibility/DavRequest.ts:204*

**Returns:** `string`

___
<a id="getheadervalue"></a>

###  getHeaderValue

▸ **getHeaderValue**(name: *`string`*): `string`

*Defined in Extensibility/DavRequest.ts:125*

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

*Defined in node_modules/@types/node/events.d.ts:19*

**Returns:** `number`

___
<a id="getoverwrite"></a>

###  getOverwrite

▸ **getOverwrite**(): `boolean`

*Defined in Extensibility/DavRequest.ts:136*

**Returns:** `boolean`

___
<a id="getrange"></a>

###  getRange

▸ **getRange**(): `Range` \| `null`

*Defined in Extensibility/DavRequest.ts:186*

**Returns:** `Range` \| `null`

___
<a id="getxmlcontent"></a>

###  getXmlContent

▸ **getXmlContent**(engine: *[DavEngine](ITHit.WebDAV.Server.DavEngine)*): `Document` \| `null`

*Defined in Extensibility/DavRequest.ts:142*

**Parameters:**

| Name | Type |
| ------ | ------ |
| engine | [DavEngine](ITHit.WebDAV.Server.DavEngine) |

**Returns:** `Document` \| `null`

___
<a id="ispaused"></a>

###  isPaused

▸ **isPaused**(): `boolean`

*Inherited from Readable.isPaused*

*Defined in node_modules/@types/node/stream.d.ts:30*

**Returns:** `boolean`

___
<a id="listenercount"></a>

###  listenerCount

▸ **listenerCount**(type: *`string` \| `symbol`*): `number`

*Inherited from EventEmitter.listenerCount*

*Overrides EventEmitter.listenerCount*

*Defined in node_modules/@types/node/events.d.ts:24*

**Parameters:**

| Name | Type |
| ------ | ------ |
| type | `string` \| `symbol` |

**Returns:** `number`

___
<a id="listeners"></a>

###  listeners

▸ **listeners**(event: *`string` \| `symbol`*): `Function`[]

*Inherited from EventEmitter.listeners*

*Overrides EventEmitter.listeners*

*Defined in node_modules/@types/node/events.d.ts:20*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |

**Returns:** `Function`[]

___
<a id="off"></a>

###  off

▸ **off**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from EventEmitter.off*

*Overrides EventEmitter.off*

*Defined in node_modules/@types/node/events.d.ts:16*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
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

▸ **on**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/stream.d.ts:61*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/stream.d.ts:62*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/stream.d.ts:63*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/stream.d.ts:64*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/stream.d.ts:65*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_modules/@types/node/stream.d.ts:66*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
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

▸ **once**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/stream.d.ts:68*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/stream.d.ts:69*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/stream.d.ts:70*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/stream.d.ts:71*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/stream.d.ts:72*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_modules/@types/node/stream.d.ts:73*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
| listener | `function` |

**Returns:** `this`

___
<a id="pause"></a>

###  pause

▸ **pause**(): `this`

*Inherited from Readable.pause*

*Defined in node_modules/@types/node/stream.d.ts:28*

**Returns:** `this`

___
<a id="pipe"></a>

###  pipe

▸ **pipe**<`T`>(destination: *`T`*, options?: *`undefined` \| `object`*): `T`

*Inherited from internal.pipe*

*Defined in node_modules/@types/node/stream.d.ts:5*

**Type parameters:**

#### T :  `WritableStream`
**Parameters:**

| Name | Type |
| ------ | ------ |
| destination | `T` |
| `Optional` options | `undefined` \| `object` |

**Returns:** `T`

___
<a id="prependlistener"></a>

###  prependListener

▸ **prependListener**(event: *"close"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"data"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"end"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"readable"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"error"*, listener: *`function`*): `this`

▸ **prependListener**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/stream.d.ts:75*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/stream.d.ts:76*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/stream.d.ts:77*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/stream.d.ts:78*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/stream.d.ts:79*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_modules/@types/node/stream.d.ts:80*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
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

▸ **prependOnceListener**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/stream.d.ts:82*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/stream.d.ts:83*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/stream.d.ts:84*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/stream.d.ts:85*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/stream.d.ts:86*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_modules/@types/node/stream.d.ts:87*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
| listener | `function` |

**Returns:** `this`

___
<a id="push"></a>

###  push

▸ **push**(chunk: *`any`*, encoding?: *`undefined` \| `string`*): `boolean`

*Inherited from Readable.push*

*Defined in node_modules/@types/node/stream.d.ts:34*

**Parameters:**

| Name | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` encoding | `undefined` \| `string` |

**Returns:** `boolean`

___
<a id="rawlisteners"></a>

###  rawListeners

▸ **rawListeners**(event: *`string` \| `symbol`*): `Function`[]

*Inherited from EventEmitter.rawListeners*

*Overrides EventEmitter.rawListeners*

*Defined in node_modules/@types/node/events.d.ts:21*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |

**Returns:** `Function`[]

___
<a id="read"></a>

###  read

▸ **read**(size?: *`undefined` \| `number`*): `any`

*Inherited from Readable.read*

*Defined in node_modules/@types/node/stream.d.ts:26*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` size | `undefined` \| `number` |

**Returns:** `any`

___
<a id="removealllisteners"></a>

###  removeAllListeners

▸ **removeAllListeners**(event?: *`string` \| `symbol`*): `this`

*Inherited from EventEmitter.removeAllListeners*

*Overrides EventEmitter.removeAllListeners*

*Defined in node_modules/@types/node/events.d.ts:17*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` event | `string` \| `symbol` |

**Returns:** `this`

___
<a id="removelistener"></a>

###  removeListener

▸ **removeListener**(event: *"close"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"data"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"end"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"readable"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"error"*, listener: *`function`*): `this`

▸ **removeListener**(event: *`string` \| `symbol`*, listener: *`function`*): `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/stream.d.ts:89*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/stream.d.ts:90*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/stream.d.ts:91*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/stream.d.ts:92*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/stream.d.ts:93*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_modules/@types/node/stream.d.ts:94*

**Parameters:**

| Name | Type |
| ------ | ------ |
| event | `string` \| `symbol` |
| listener | `function` |

**Returns:** `this`

___
<a id="resume"></a>

###  resume

▸ **resume**(): `this`

*Inherited from Readable.resume*

*Defined in node_modules/@types/node/stream.d.ts:29*

**Returns:** `this`

___
<a id="setencoding"></a>

###  setEncoding

▸ **setEncoding**(encoding: *`string`*): `this`

*Inherited from Readable.setEncoding*

*Defined in node_modules/@types/node/stream.d.ts:27*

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

*Defined in node_modules/@types/node/events.d.ts:18*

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

*Defined in node_modules/@types/node/http.d.ts:187*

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

*Defined in Extensibility/DavRequest.ts:229*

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

*Defined in node_modules/@types/node/stream.d.ts:31*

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

*Defined in node_modules/@types/node/stream.d.ts:32*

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

*Defined in node_modules/@types/node/stream.d.ts:33*

**Parameters:**

| Name | Type |
| ------ | ------ |
| oldStream | `ReadableStream` |

**Returns:** `this`

___
<a id="listenercount-1"></a>

### `<Static>` listenerCount

▸ **listenerCount**(emitter: *`EventEmitter`*, event: *`string` \| `symbol`*): `number`

*Inherited from EventEmitter.listenerCount*

*Defined in node_modules/@types/node/events.d.ts:7*



 
 *__deprecated__*: since v4.0.0
 



**Parameters:**

| Name | Type |
| ------ | ------ |
| emitter | `EventEmitter` |
| event | `string` \| `symbol` |

**Returns:** `number`

___

