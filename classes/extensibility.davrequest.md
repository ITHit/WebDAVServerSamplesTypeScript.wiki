[ithit.webdav.server](../wiki) > [Extensibility](extensibility) > [DavRequest](extensibility.davrequest)

# Class: DavRequest

Represents an incoming HTTP request.

*__remarks__*: 

*__param__*: [ClientLockTokens](extensibility.davrequest#clientlocktokens) property provides access to the lock tokens send by WebDAV client. Before modifying locked WebDAV Class 2 server items you must check if client provided necessary lock token.

*__param__*: Usually you do not have to implement this class if you host your server in ASP.NET/IIS or in HttpListener as there are overloaded constructors of [DavContextBase](davcontextbase) optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can derive your class from this class if you host your server in any other environment and pass it to [DavContextBase](davcontextbase) constructor.

## Hierarchy

 `IncomingMessage`

**↳ DavRequest**

## Implements

* `ReadableStream`

## Index

### Constructors

* [constructor](extensibility.davrequest#constructor)

### Properties

* [body](extensibility.davrequest#body)
* [connection](extensibility.davrequest#connection)
* [headers](extensibility.davrequest#headers)
* [httpVersion](extensibility.davrequest#httpversion)
* [httpVersionMajor](extensibility.davrequest#httpversionmajor)
* [httpVersionMinor](extensibility.davrequest#httpversionminor)
* [method](extensibility.davrequest#method)
* [protocol](extensibility.davrequest#protocol)
* [rawHeaders](extensibility.davrequest#rawheaders)
* [rawTrailers](extensibility.davrequest#rawtrailers)
* [readable](extensibility.davrequest#readable)
* [readableHighWaterMark](extensibility.davrequest#readablehighwatermark)
* [readableLength](extensibility.davrequest#readablelength)
* [socket](extensibility.davrequest#socket)
* [statusCode](extensibility.davrequest#statuscode)
* [statusMessage](extensibility.davrequest#statusmessage)
* [trailers](extensibility.davrequest#trailers)
* [url](extensibility.davrequest#url)
* [defaultMaxListeners](extensibility.davrequest#defaultmaxlisteners)

### Accessors

* [ApplicationPath](extensibility.davrequest#applicationpath)
* [ClientLockTokens](extensibility.davrequest#clientlocktokens)
* [Headers](extensibility.davrequest#headers-1)
* [HttpMethod](extensibility.davrequest#httpmethod)
* [RawUrl](extensibility.davrequest#rawurl)
* [UrlPrefix](extensibility.davrequest#urlprefix)

### Methods

* [GetDepth](extensibility.davrequest#getdepth)
* [GetXmlContent](extensibility.davrequest#getxmlcontent)
* [__@asyncIterator](extensibility.davrequest#___asynciterator)
* [_destroy](extensibility.davrequest#_destroy)
* [_read](extensibility.davrequest#_read)
* [addListener](extensibility.davrequest#addlistener)
* [destroy](extensibility.davrequest#destroy)
* [emit](extensibility.davrequest#emit)
* [eventNames](extensibility.davrequest#eventnames)
* [getMaxListeners](extensibility.davrequest#getmaxlisteners)
* [isPaused](extensibility.davrequest#ispaused)
* [listenerCount](extensibility.davrequest#listenercount)
* [listeners](extensibility.davrequest#listeners)
* [off](extensibility.davrequest#off)
* [on](extensibility.davrequest#on)
* [once](extensibility.davrequest#once)
* [pause](extensibility.davrequest#pause)
* [pipe](extensibility.davrequest#pipe)
* [prependListener](extensibility.davrequest#prependlistener)
* [prependOnceListener](extensibility.davrequest#prependoncelistener)
* [push](extensibility.davrequest#push)
* [rawListeners](extensibility.davrequest#rawlisteners)
* [read](extensibility.davrequest#read)
* [removeAllListeners](extensibility.davrequest#removealllisteners)
* [removeListener](extensibility.davrequest#removelistener)
* [resume](extensibility.davrequest#resume)
* [setEncoding](extensibility.davrequest#setencoding)
* [setMaxListeners](extensibility.davrequest#setmaxlisteners)
* [setTimeout](extensibility.davrequest#settimeout)
* [unpipe](extensibility.davrequest#unpipe)
* [unshift](extensibility.davrequest#unshift)
* [wrap](extensibility.davrequest#wrap)
* [listenerCount](extensibility.davrequest#listenercount-1)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavRequest**(socket: *`Socket`*): [DavRequest](extensibility.davrequest)

*Inherited from IncomingMessage.__constructor*

*Overrides Readable.__constructor*

*Defined in node_@types/node/index.d.ts:1196*

**Parameters:**

| Param | Type |
| ------ | ------ |
| socket | `Socket` |

**Returns:** [DavRequest](extensibility.davrequest)

___

## Properties

<a id="body"></a>

###  body

**● body**: *`Buffer`*

*Defined in Extensibility/DavRequest.ts:36*

___
<a id="connection"></a>

###  connection

**● connection**: *`Socket`*

*Inherited from IncomingMessage.connection*

*Defined in node_@types/node/index.d.ts:1202*

___
<a id="headers"></a>

###  headers

**● headers**: *`IncomingHttpHeaders`*

*Inherited from IncomingMessage.headers*

*Defined in node_@types/node/index.d.ts:1203*

___
<a id="httpversion"></a>

###  httpVersion

**● httpVersion**: *`string`*

*Inherited from IncomingMessage.httpVersion*

*Defined in node_@types/node/index.d.ts:1199*

___
<a id="httpversionmajor"></a>

###  httpVersionMajor

**● httpVersionMajor**: *`number`*

*Inherited from IncomingMessage.httpVersionMajor*

*Defined in node_@types/node/index.d.ts:1200*

___
<a id="httpversionminor"></a>

###  httpVersionMinor

**● httpVersionMinor**: *`number`*

*Inherited from IncomingMessage.httpVersionMinor*

*Defined in node_@types/node/index.d.ts:1201*

___
<a id="method"></a>

### `<Optional>` method

**● method**: * `undefined` &#124; `string`
*

*Inherited from IncomingMessage.method*

*Defined in node_@types/node/index.d.ts:1211*

Only valid for request obtained from http.Server.

___
<a id="protocol"></a>

### `<Optional>` protocol

**● protocol**: * `undefined` &#124; `string`
*

*Defined in Extensibility/DavRequest.ts:38*

___
<a id="rawheaders"></a>

###  rawHeaders

**● rawHeaders**: *`string`[]*

*Inherited from IncomingMessage.rawHeaders*

*Defined in node_@types/node/index.d.ts:1204*

___
<a id="rawtrailers"></a>

###  rawTrailers

**● rawTrailers**: *`string`[]*

*Inherited from IncomingMessage.rawTrailers*

*Defined in node_@types/node/index.d.ts:1206*

___
<a id="readable"></a>

###  readable

**● readable**: *`boolean`*

*Inherited from Readable.readable*

*Defined in node_@types/node/index.d.ts:6059*

___
<a id="readablehighwatermark"></a>

###  readableHighWaterMark

**● readableHighWaterMark**: *`number`*

*Inherited from Readable.readableHighWaterMark*

*Defined in node_@types/node/index.d.ts:6060*

___
<a id="readablelength"></a>

###  readableLength

**● readableLength**: *`number`*

*Inherited from Readable.readableLength*

*Defined in node_@types/node/index.d.ts:6061*

___
<a id="socket"></a>

###  socket

**● socket**: *`Socket`*

*Inherited from IncomingMessage.socket*

*Defined in node_@types/node/index.d.ts:1224*

___
<a id="statuscode"></a>

### `<Optional>` statusCode

**● statusCode**: * `undefined` &#124; `number`
*

*Inherited from IncomingMessage.statusCode*

*Defined in node_@types/node/index.d.ts:1219*

Only valid for response obtained from http.ClientRequest.

___
<a id="statusmessage"></a>

### `<Optional>` statusMessage

**● statusMessage**: * `undefined` &#124; `string`
*

*Inherited from IncomingMessage.statusMessage*

*Defined in node_@types/node/index.d.ts:1223*

Only valid for response obtained from http.ClientRequest.

___
<a id="trailers"></a>

###  trailers

**● trailers**: *`object`*

*Inherited from IncomingMessage.trailers*

*Defined in node_@types/node/index.d.ts:1205*

#### Type declaration

[key: `string`]:  `string` &#124; `undefined`

___
<a id="url"></a>

###  url

**● url**: *`string`*

*Overrides IncomingMessage.url*

*Defined in Extensibility/DavRequest.ts:34*

___
<a id="defaultmaxlisteners"></a>

### `<Static>` defaultMaxListeners

**● defaultMaxListeners**: *`number`*

*Inherited from EventEmitter.defaultMaxListeners*

*Defined in node_@types/node/index.d.ts:1025*

___

## Accessors

<a id="applicationpath"></a>

###  ApplicationPath

getApplicationPath(): `string`

*Defined in Extensibility/DavRequest.ts:60*

Gets virtual application root path on the server.

*__value__*: The virtual path of the current application.

**Returns:** `string`

___
<a id="clientlocktokens"></a>

###  ClientLockTokens

getClientLockTokens(): `IList`<`string`>

*Defined in Extensibility/DavRequest.ts:126*

Gets a list of lock tokens submitted by client.

*__value__*: StringCollection object containing collection of lock tokens submitted by client.

*__remarks__*: ClientLockTokens property provides access to the list of lock tokens submitted by client. These lock tokens were generated during the call to your {@link ILock.LockAsync} method implementation, associated with the item and returned to client. When WebDAV client is modifying any server item it sends back to server the list of lock tokens. In your WebDAV server Class 2 implementation before modifying any locked items you must check if WebDAV client provided necessary lock token.

**Returns:** `IList`<`string`>

___
<a id="headers-1"></a>

###  Headers

getHeaders(): `IDictionary`<`string`, `string`>

*Defined in Extensibility/DavRequest.ts:76*

Gets a collection of HTTP headers.

*__value__*: A NameValueCollection of headers.

**Returns:** `IDictionary`<`string`, `string`>

___
<a id="httpmethod"></a>

###  HttpMethod

getHttpMethod(): `string`

*Defined in Extensibility/DavRequest.ts:68*

Gets the HTTP method specified by the client.

*__value__*: A String that contains the method used in the request.

**Returns:** `string`

___
<a id="rawurl"></a>

###  RawUrl

getRawUrl(): `string`

*Defined in Extensibility/DavRequest.ts:44*

Gets information about the URL of the current request.

*__value__*: Url, like /somefolder/?query

**Returns:** `string`

___
<a id="urlprefix"></a>

###  UrlPrefix

getUrlPrefix(): `string`

*Defined in Extensibility/DavRequest.ts:52*

Gets concatenated request scheme, host and port, like: [http://www.ithit.com:8080](http://www.ithit.com:8080)

*__value__*: Concatenated scheme, host and port.

**Returns:** `string`

___

## Methods

<a id="getdepth"></a>

###  GetDepth

▸ **GetDepth**(defaultDepth?: *`Depth`*): `Depth`

*Defined in Extensibility/DavRequest.ts:198*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Default value` defaultDepth | `Depth` |  Depth.Infinity |

**Returns:** `Depth`

___
<a id="getxmlcontent"></a>

###  GetXmlContent

▸ **GetXmlContent**(engine: *[DavEngine](davengine)*):  `Document` &#124; `null`

*Defined in Extensibility/DavRequest.ts:176*

**Parameters:**

| Param | Type |
| ------ | ------ |
| engine | [DavEngine](davengine) |

**Returns:**  `Document` &#124; `null`

___
<a id="___asynciterator"></a>

###  __@asyncIterator

▸ **__@asyncIterator**(): `AsyncIterableIterator`<`any`>

*Inherited from Readable.[Symbol.asyncIterator]*

*Defined in node_@types/node/index.d.ts:6134*

**Returns:** `AsyncIterableIterator`<`any`>

___
<a id="_destroy"></a>

###  _destroy

▸ **_destroy**(error: * `Error` &#124; `null`*, callback: *`function`*): `void`

*Inherited from Readable._destroy*

*Defined in node_@types/node/index.d.ts:6073*

**Parameters:**

| Param | Type |
| ------ | ------ |
| error |  `Error` &#124; `null`|
| callback | `function` |

**Returns:** `void`

___
<a id="_read"></a>

###  _read

▸ **_read**(size: *`number`*): `void`

*Inherited from Readable._read*

*Defined in node_@types/node/index.d.ts:6063*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:6085*

Event emitter The defined events on documents including:

1.  close
2.  data
3.  end
4.  readable
5.  error

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6086*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6087*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6088*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6089*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6090*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="destroy"></a>

###  destroy

▸ **destroy**(error?: *[Error](logger.loglevel#error)*): `void`

*Inherited from IncomingMessage.destroy*

*Overrides Readable.destroy*

*Defined in node_@types/node/index.d.ts:1225*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` error | [Error](logger.loglevel#error) |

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

*Defined in node_@types/node/index.d.ts:6092*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6093*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| chunk | `any` |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6094*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6095*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6096*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| err | `Error` |

**Returns:** `boolean`

*Inherited from Readable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6097*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:1040*

**Returns:** `Array`< `string` &#124; `symbol`>

___
<a id="getmaxlisteners"></a>

###  getMaxListeners

▸ **getMaxListeners**(): `number`

*Inherited from EventEmitter.getMaxListeners*

*Overrides EventEmitter.getMaxListeners*

*Defined in node_@types/node/index.d.ts:1036*

**Returns:** `number`

___
<a id="ispaused"></a>

###  isPaused

▸ **isPaused**(): `boolean`

*Inherited from Readable.isPaused*

*Defined in node_@types/node/index.d.ts:6068*

**Returns:** `boolean`

___
<a id="listenercount"></a>

###  listenerCount

▸ **listenerCount**(type: * `string` &#124; `symbol`*): `number`

*Inherited from EventEmitter.listenerCount*

*Overrides EventEmitter.listenerCount*

*Defined in node_@types/node/index.d.ts:1041*

**Parameters:**

| Param | Type |
| ------ | ------ |
| type |  `string` &#124; `symbol`|

**Returns:** `number`

___
<a id="listeners"></a>

###  listeners

▸ **listeners**(event: * `string` &#124; `symbol`*): `Function`[]

*Inherited from EventEmitter.listeners*

*Overrides EventEmitter.listeners*

*Defined in node_@types/node/index.d.ts:1037*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|

**Returns:** `Function`[]

___
<a id="off"></a>

###  off

▸ **off**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from EventEmitter.off*

*Overrides EventEmitter.off*

*Defined in node_@types/node/index.d.ts:1033*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:6099*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6100*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6101*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6102*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6103*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6104*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:6106*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6107*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6108*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6109*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6110*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6111*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="pause"></a>

###  pause

▸ **pause**(): `this`

*Inherited from Readable.pause*

*Defined in node_@types/node/index.d.ts:6066*

**Returns:** `this`

___
<a id="pipe"></a>

###  pipe

▸ **pipe**T(destination: *`T`*, options?: * `undefined` &#124; `object`*): `T`

*Inherited from internal.pipe*

*Defined in node_@types/node/index.d.ts:6044*

**Type parameters:**

#### T :  `WritableStream`
**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:6113*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6114*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6115*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6116*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6117*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6118*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:6120*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6121*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6122*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6123*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6124*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6125*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="push"></a>

###  push

▸ **push**(chunk: *`any`*, encoding?: * `undefined` &#124; `string`*): `boolean`

*Inherited from Readable.push*

*Defined in node_@types/node/index.d.ts:6072*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:1038*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|

**Returns:** `Function`[]

___
<a id="read"></a>

###  read

▸ **read**(size?: * `undefined` &#124; `number`*): `any`

*Inherited from Readable.read*

*Defined in node_@types/node/index.d.ts:6064*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` size |  `undefined` &#124; `number`|

**Returns:** `any`

___
<a id="removealllisteners"></a>

###  removeAllListeners

▸ **removeAllListeners**(event?: * `string` &#124; `symbol`*): `this`

*Inherited from EventEmitter.removeAllListeners*

*Overrides EventEmitter.removeAllListeners*

*Defined in node_@types/node/index.d.ts:1034*

**Parameters:**

| Param | Type |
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

*Defined in node_@types/node/index.d.ts:6127*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6128*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "data" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6129*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "end" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6130*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "readable" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6131*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Readable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6132*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="resume"></a>

###  resume

▸ **resume**(): `this`

*Inherited from Readable.resume*

*Defined in node_@types/node/index.d.ts:6067*

**Returns:** `this`

___
<a id="setencoding"></a>

###  setEncoding

▸ **setEncoding**(encoding: *`string`*): `this`

*Inherited from Readable.setEncoding*

*Defined in node_@types/node/index.d.ts:6065*

**Parameters:**

| Param | Type |
| ------ | ------ |
| encoding | `string` |

**Returns:** `this`

___
<a id="setmaxlisteners"></a>

###  setMaxListeners

▸ **setMaxListeners**(n: *`number`*): `this`

*Inherited from EventEmitter.setMaxListeners*

*Overrides EventEmitter.setMaxListeners*

*Defined in node_@types/node/index.d.ts:1035*

**Parameters:**

| Param | Type |
| ------ | ------ |
| n | `number` |

**Returns:** `this`

___
<a id="settimeout"></a>

###  setTimeout

▸ **setTimeout**(msecs: *`number`*, callback: *`function`*): `this`

*Inherited from IncomingMessage.setTimeout*

*Defined in node_@types/node/index.d.ts:1207*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msecs | `number` |
| callback | `function` |

**Returns:** `this`

___
<a id="unpipe"></a>

###  unpipe

▸ **unpipe**T(destination?: *[T]()*): `this`

*Inherited from Readable.unpipe*

*Defined in node_@types/node/index.d.ts:6069*

**Type parameters:**

#### T :  `WritableStream`
**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` destination | [T]() |

**Returns:** `this`

___
<a id="unshift"></a>

###  unshift

▸ **unshift**(chunk: *`any`*): `void`

*Inherited from Readable.unshift*

*Defined in node_@types/node/index.d.ts:6070*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunk | `any` |

**Returns:** `void`

___
<a id="wrap"></a>

###  wrap

▸ **wrap**(oldStream: *`ReadableStream`*): `this`

*Inherited from Readable.wrap*

*Defined in node_@types/node/index.d.ts:6071*

**Parameters:**

| Param | Type |
| ------ | ------ |
| oldStream | `ReadableStream` |

**Returns:** `this`

___
<a id="listenercount-1"></a>

### `<Static>` listenerCount

▸ **listenerCount**(emitter: *`EventEmitter`*, event: * `string` &#124; `symbol`*): `number`

*Inherited from EventEmitter.listenerCount*

*Defined in node_@types/node/index.d.ts:1024*

*__deprecated__*: since v4.0.0

**Parameters:**

| Param | Type |
| ------ | ------ |
| emitter | `EventEmitter` |
| event |  `string` &#124; `symbol`|

**Returns:** `number`

___

