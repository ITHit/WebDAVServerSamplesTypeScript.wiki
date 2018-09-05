[ithit.webdav.server](../wiki) > [Extensibility](extensibility) > [DavResponse](extensibility.davresponse)

# Class: DavResponse

Represents HTTP response.
*__remarks__*: Usually you do not have to implement this interfaces if you host your server in ASP.NET/IIS or in HttpListener as [DavContextBase](davcontextbase) provides overloaded constructors optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can implement this interface if you host your server in any other environment and pass it to [DavContextBase](davcontextbase) constructor.

## Hierarchy

 `ServerResponse`

**↳ DavResponse**

## Implements

* `WritableStream`

## Index

### Constructors

* [constructor](extensibility.davresponse#constructor)

### Properties

* [chunkedEncoding](extensibility.davresponse#chunkedencoding)
* [connection](extensibility.davresponse#connection)
* [finished](extensibility.davresponse#finished)
* [headersSent](extensibility.davresponse#headerssent)
* [sendDate](extensibility.davresponse#senddate)
* [shouldKeepAlive](extensibility.davresponse#shouldkeepalive)
* [upgrading](extensibility.davresponse#upgrading)
* [useChunkedEncodingByDefault](extensibility.davresponse#usechunkedencodingbydefault)
* [writable](extensibility.davresponse#writable)
* [writableHighWaterMark](extensibility.davresponse#writablehighwatermark)
* [writableLength](extensibility.davresponse#writablelength)
* [defaultMaxListeners](extensibility.davresponse#defaultmaxlisteners)

### Accessors

* [ContentEncoding](extensibility.davresponse#contentencoding)
* [ContentLength](extensibility.davresponse#contentlength)
* [ContentType](extensibility.davresponse#contenttype)
* [IsClientConnected](extensibility.davresponse#isclientconnected)
* [OutputStream](extensibility.davresponse#outputstream)
* [statusCode](extensibility.davresponse#statuscode)
* [statusMessage](extensibility.davresponse#statusmessage)

### Methods

* [AddHeader](extensibility.davresponse#addheader)
* [Clear](extensibility.davresponse#clear)
* [_destroy](extensibility.davresponse#_destroy)
* [_final](extensibility.davresponse#_final)
* [_write](extensibility.davresponse#_write)
* [_writev](extensibility.davresponse#_writev)
* [addListener](extensibility.davresponse#addlistener)
* [addTrailers](extensibility.davresponse#addtrailers)
* [assignSocket](extensibility.davresponse#assignsocket)
* [cork](extensibility.davresponse#cork)
* [destroy](extensibility.davresponse#destroy)
* [detachSocket](extensibility.davresponse#detachsocket)
* [emit](extensibility.davresponse#emit)
* [end](extensibility.davresponse#end)
* [eventNames](extensibility.davresponse#eventnames)
* [flushHeaders](extensibility.davresponse#flushheaders)
* [getHeader](extensibility.davresponse#getheader)
* [getHeaderNames](extensibility.davresponse#getheadernames)
* [getHeaders](extensibility.davresponse#getheaders)
* [getMaxListeners](extensibility.davresponse#getmaxlisteners)
* [hasHeader](extensibility.davresponse#hasheader)
* [listenerCount](extensibility.davresponse#listenercount)
* [listeners](extensibility.davresponse#listeners)
* [off](extensibility.davresponse#off)
* [on](extensibility.davresponse#on)
* [once](extensibility.davresponse#once)
* [pipe](extensibility.davresponse#pipe)
* [prependListener](extensibility.davresponse#prependlistener)
* [prependOnceListener](extensibility.davresponse#prependoncelistener)
* [rawListeners](extensibility.davresponse#rawlisteners)
* [removeAllListeners](extensibility.davresponse#removealllisteners)
* [removeHeader](extensibility.davresponse#removeheader)
* [removeListener](extensibility.davresponse#removelistener)
* [setDefaultEncoding](extensibility.davresponse#setdefaultencoding)
* [setHeader](extensibility.davresponse#setheader)
* [setMaxListeners](extensibility.davresponse#setmaxlisteners)
* [setTimeout](extensibility.davresponse#settimeout)
* [uncork](extensibility.davresponse#uncork)
* [write](extensibility.davresponse#write)
* [writeContinue](extensibility.davresponse#writecontinue)
* [writeHead](extensibility.davresponse#writehead)
* [listenerCount](extensibility.davresponse#listenercount-1)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavResponse**(req: *`IncomingMessage`*): [DavResponse](extensibility.davresponse)

*Inherited from ServerResponse.__constructor*

*Overrides OutgoingMessage.__constructor*

*Defined in node_@types/node/index.d.ts:1168*

**Parameters:**

| Param | Type |
| ------ | ------ |
| req | `IncomingMessage` |

**Returns:** [DavResponse](extensibility.davresponse)

___

## Properties

<a id="chunkedencoding"></a>

###  chunkedEncoding

**● chunkedEncoding**: *`boolean`*

*Inherited from OutgoingMessage.chunkedEncoding*

*Defined in node_@types/node/index.d.ts:1144*

___
<a id="connection"></a>

###  connection

**● connection**: *`Socket`*

*Inherited from OutgoingMessage.connection*

*Defined in node_@types/node/index.d.ts:1150*

___
<a id="finished"></a>

###  finished

**● finished**: *`boolean`*

*Inherited from OutgoingMessage.finished*

*Defined in node_@types/node/index.d.ts:1148*

___
<a id="headerssent"></a>

###  headersSent

**● headersSent**: *`boolean`*

*Inherited from OutgoingMessage.headersSent*

*Defined in node_@types/node/index.d.ts:1149*

___
<a id="senddate"></a>

###  sendDate

**● sendDate**: *`boolean`*

*Inherited from OutgoingMessage.sendDate*

*Defined in node_@types/node/index.d.ts:1147*

___
<a id="shouldkeepalive"></a>

###  shouldKeepAlive

**● shouldKeepAlive**: *`boolean`*

*Inherited from OutgoingMessage.shouldKeepAlive*

*Defined in node_@types/node/index.d.ts:1145*

___
<a id="upgrading"></a>

###  upgrading

**● upgrading**: *`boolean`*

*Inherited from OutgoingMessage.upgrading*

*Defined in node_@types/node/index.d.ts:1143*

___
<a id="usechunkedencodingbydefault"></a>

###  useChunkedEncodingByDefault

**● useChunkedEncodingByDefault**: *`boolean`*

*Inherited from OutgoingMessage.useChunkedEncodingByDefault*

*Defined in node_@types/node/index.d.ts:1146*

___
<a id="writable"></a>

###  writable

**● writable**: *`boolean`*

*Inherited from Writable.writable*

*Defined in node_@types/node/index.d.ts:6148*

___
<a id="writablehighwatermark"></a>

###  writableHighWaterMark

**● writableHighWaterMark**: *`number`*

*Inherited from Writable.writableHighWaterMark*

*Defined in node_@types/node/index.d.ts:6149*

___
<a id="writablelength"></a>

###  writableLength

**● writableLength**: *`number`*

*Inherited from Writable.writableLength*

*Defined in node_@types/node/index.d.ts:6150*

___
<a id="defaultmaxlisteners"></a>

### `<Static>` defaultMaxListeners

**● defaultMaxListeners**: *`number`*

*Inherited from EventEmitter.defaultMaxListeners*

*Defined in node_@types/node/index.d.ts:1025*

___

## Accessors

<a id="contentencoding"></a>

###  ContentEncoding

setContentEncoding(value: *`BufferEncoding`*): `any`

*Defined in Extensibility.module/DavResponse.ts:40*

Sets the HTTP character set of the output stream.
*__value__*: A Encoding object containing information about the character set of the current response.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `BufferEncoding` |

**Returns:** `any`

___
<a id="contentlength"></a>

###  ContentLength

setContentLength(value: *`number`*): `any`

*Defined in Extensibility.module/DavResponse.ts:46*

Sets the content length of the output stream.
*__value__*: The value of the response's Content-Length header.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `any`

___
<a id="contenttype"></a>

###  ContentType

setContentType(value: *`string`*): `any`

*Defined in Extensibility.module/DavResponse.ts:34*

Sets the HTTP MIME type of the output stream.
*__value__*: The HTTP MIME type of the output stream.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `any`

___
<a id="isclientconnected"></a>

###  IsClientConnected

getIsClientConnected(): `boolean`

*Defined in Extensibility.module/DavResponse.ts:70*

Gets a valus indicating whether client is still connected.
*__remarks__*: Most probably this property will be refreshed only when some data fails to send to client.

**Returns:** `boolean`

___
<a id="outputstream"></a>

###  OutputStream

getOutputStream(): `WriteStream`

*Defined in Extensibility.module/DavResponse.ts:52*

Enables binary output to the outgoing HTTP content body.
*__value__*: An IO {@link System.IO.Stream} representing the raw contents of the outgoing HTTP content body.

**Returns:** `WriteStream`

___
<a id="statuscode"></a>

###  statusCode

getstatusCode(): `number`setstatusCode(value: *`number`*): `any`

*Overrides ServerResponse.statusCode*

*Defined in Extensibility.module/DavResponse.ts:21*

Gets or sets the HTTP status code of the output returned to the client.
*__value__*: An Integer representing the status of the HTTP output returned to the client.

**Returns:** `number`

*Overrides ServerResponse.statusCode*

*Defined in Extensibility.module/DavResponse.ts:22*

Gets or sets the HTTP status code of the output returned to the client.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `any`

___
<a id="statusmessage"></a>

###  statusMessage

setstatusMessage(value: *`string`*): `any`

*Overrides ServerResponse.statusMessage*

*Defined in Extensibility.module/DavResponse.ts:28*

Sets the HTTP status string of the output returned to the client.
*__value__*: A string describing the status of the HTTP output returned to the client.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `any`

___

## Methods

<a id="addheader"></a>

### `<Abstract>` AddHeader

▸ **AddHeader**(name: *`string`*, value: *`string`*): `void`

*Defined in Extensibility.module/DavResponse.ts:59*

Adds the specified header and value to the HTTP headers for this response.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  The name of the HTTP header to set. |
| value | `string` |  The value for the name header. |

**Returns:** `void`

___
<a id="clear"></a>

### `<Abstract>` Clear

▸ **Clear**(): `void`

*Defined in Extensibility.module/DavResponse.ts:64*

Clears all content output from the buffer stream.

**Returns:** `void`

___
<a id="_destroy"></a>

###  _destroy

▸ **_destroy**(error: * `Error` &#124; `null`*, callback: *`function`*): `void`

*Inherited from Writable._destroy*

*Defined in node_@types/node/index.d.ts:6154*

**Parameters:**

| Param | Type |
| ------ | ------ |
| error |  `Error` &#124; `null`|
| callback | `function` |

**Returns:** `void`

___
<a id="_final"></a>

###  _final

▸ **_final**(callback: *`function`*): `void`

*Inherited from Writable._final*

*Defined in node_@types/node/index.d.ts:6155*

**Parameters:**

| Param | Type |
| ------ | ------ |
| callback | `function` |

**Returns:** `void`

___
<a id="_write"></a>

###  _write

▸ **_write**(chunk: *`any`*, encoding: *`string`*, callback: *`function`*): `void`

*Inherited from Writable._write*

*Defined in node_@types/node/index.d.ts:6152*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunk | `any` |
| encoding | `string` |
| callback | `function` |

**Returns:** `void`

___
<a id="_writev"></a>

### `<Optional>` _writev

▸ **_writev**(chunks: *`Array`<`object`>*, callback: *`function`*): `void`

*Inherited from Writable._writev*

*Defined in node_@types/node/index.d.ts:6153*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunks | `Array`<`object`> |
| callback | `function` |

**Returns:** `void`

___
<a id="addlistener"></a>

###  addListener

▸ **addListener**(event: *"close"*, listener: *`function`*): `this`

▸ **addListener**(event: *"drain"*, listener: *`function`*): `this`

▸ **addListener**(event: *"error"*, listener: *`function`*): `this`

▸ **addListener**(event: *"finish"*, listener: *`function`*): `this`

▸ **addListener**(event: *"pipe"*, listener: *`function`*): `this`

▸ **addListener**(event: *"unpipe"*, listener: *`function`*): `this`

▸ **addListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6176*

Event emitter The defined events on documents including:

1.  close
2.  drain
3.  error
4.  finish
5.  pipe
6.  unpipe

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6177*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6178*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6179*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6180*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6181*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.addListener*

*Overrides EventEmitter.addListener*

*Defined in node_@types/node/index.d.ts:6182*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="addtrailers"></a>

###  addTrailers

▸ **addTrailers**(headers: * `OutgoingHttpHeaders` &#124; `Array`<[`string`, `string`]>*): `void`

*Inherited from OutgoingMessage.addTrailers*

*Defined in node_@types/node/index.d.ts:1161*

**Parameters:**

| Param | Type |
| ------ | ------ |
| headers |  `OutgoingHttpHeaders` &#124; `Array`<[`string`, `string`]>|

**Returns:** `void`

___
<a id="assignsocket"></a>

###  assignSocket

▸ **assignSocket**(socket: *`Socket`*): `void`

*Inherited from ServerResponse.assignSocket*

*Defined in node_@types/node/index.d.ts:1172*

**Parameters:**

| Param | Type |
| ------ | ------ |
| socket | `Socket` |

**Returns:** `void`

___
<a id="cork"></a>

###  cork

▸ **cork**(): `void`

*Inherited from Writable.cork*

*Defined in node_@types/node/index.d.ts:6162*

**Returns:** `void`

___
<a id="destroy"></a>

###  destroy

▸ **destroy**(error?: *[Error](logger.loglevel#error)*): `void`

*Inherited from Writable.destroy*

*Defined in node_@types/node/index.d.ts:6164*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` error | [Error](logger.loglevel#error) |

**Returns:** `void`

___
<a id="detachsocket"></a>

###  detachSocket

▸ **detachSocket**(socket: *`Socket`*): `void`

*Inherited from ServerResponse.detachSocket*

*Defined in node_@types/node/index.d.ts:1173*

**Parameters:**

| Param | Type |
| ------ | ------ |
| socket | `Socket` |

**Returns:** `void`

___
<a id="emit"></a>

###  emit

▸ **emit**(event: *"close"*): `boolean`

▸ **emit**(event: *"drain"*): `boolean`

▸ **emit**(event: *"error"*, err: *`Error`*): `boolean`

▸ **emit**(event: *"finish"*): `boolean`

▸ **emit**(event: *"pipe"*, src: *`Readable`*): `boolean`

▸ **emit**(event: *"unpipe"*, src: *`Readable`*): `boolean`

▸ **emit**(event: * `string` &#124; `symbol`*, ...args: *`any`[]*): `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6184*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |

**Returns:** `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6185*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |

**Returns:** `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6186*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| err | `Error` |

**Returns:** `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6187*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |

**Returns:** `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6188*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| src | `Readable` |

**Returns:** `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6189*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| src | `Readable` |

**Returns:** `boolean`

*Inherited from Writable.emit*

*Overrides EventEmitter.emit*

*Defined in node_@types/node/index.d.ts:6190*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| `Rest` args | `any`[] |

**Returns:** `boolean`

___
<a id="end"></a>

###  end

▸ **end**(cb?: * `undefined` &#124; `function`*): `void`

▸ **end**(chunk: *`any`*, cb?: * `undefined` &#124; `function`*): `void`

▸ **end**(chunk: *`any`*, encoding?: * `undefined` &#124; `string`*, cb?: * `undefined` &#124; `function`*): `void`

*Inherited from Writable.end*

*Defined in node_@types/node/index.d.ts:6159*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `void`

*Inherited from Writable.end*

*Defined in node_@types/node/index.d.ts:6160*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `void`

*Inherited from Writable.end*

*Defined in node_@types/node/index.d.ts:6161*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` encoding |  `undefined` &#124; `string`|
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `void`

___
<a id="eventnames"></a>

###  eventNames

▸ **eventNames**(): `Array`< `string` &#124; `symbol`>

*Inherited from EventEmitter.eventNames*

*Overrides EventEmitter.eventNames*

*Defined in node_@types/node/index.d.ts:1040*

**Returns:** `Array`< `string` &#124; `symbol`>

___
<a id="flushheaders"></a>

###  flushHeaders

▸ **flushHeaders**(): `void`

*Inherited from OutgoingMessage.flushHeaders*

*Defined in node_@types/node/index.d.ts:1162*

**Returns:** `void`

___
<a id="getheader"></a>

###  getHeader

▸ **getHeader**(name: *`string`*):  `number` &#124; `string` &#124; `string`[] &#124; `undefined`

*Inherited from OutgoingMessage.getHeader*

*Defined in node_@types/node/index.d.ts:1156*

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |

**Returns:**  `number` &#124; `string` &#124; `string`[] &#124; `undefined`

___
<a id="getheadernames"></a>

###  getHeaderNames

▸ **getHeaderNames**(): `string`[]

*Inherited from OutgoingMessage.getHeaderNames*

*Defined in node_@types/node/index.d.ts:1158*

**Returns:** `string`[]

___
<a id="getheaders"></a>

###  getHeaders

▸ **getHeaders**(): `OutgoingHttpHeaders`

*Inherited from OutgoingMessage.getHeaders*

*Defined in node_@types/node/index.d.ts:1157*

**Returns:** `OutgoingHttpHeaders`

___
<a id="getmaxlisteners"></a>

###  getMaxListeners

▸ **getMaxListeners**(): `number`

*Inherited from EventEmitter.getMaxListeners*

*Overrides EventEmitter.getMaxListeners*

*Defined in node_@types/node/index.d.ts:1036*

**Returns:** `number`

___
<a id="hasheader"></a>

###  hasHeader

▸ **hasHeader**(name: *`string`*): `boolean`

*Inherited from OutgoingMessage.hasHeader*

*Defined in node_@types/node/index.d.ts:1159*

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |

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

▸ **on**(event: *"drain"*, listener: *`function`*): `this`

▸ **on**(event: *"error"*, listener: *`function`*): `this`

▸ **on**(event: *"finish"*, listener: *`function`*): `this`

▸ **on**(event: *"pipe"*, listener: *`function`*): `this`

▸ **on**(event: *"unpipe"*, listener: *`function`*): `this`

▸ **on**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6192*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6193*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6194*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6195*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6196*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6197*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.on*

*Overrides EventEmitter.on*

*Defined in node_@types/node/index.d.ts:6198*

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

▸ **once**(event: *"drain"*, listener: *`function`*): `this`

▸ **once**(event: *"error"*, listener: *`function`*): `this`

▸ **once**(event: *"finish"*, listener: *`function`*): `this`

▸ **once**(event: *"pipe"*, listener: *`function`*): `this`

▸ **once**(event: *"unpipe"*, listener: *`function`*): `this`

▸ **once**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6200*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6201*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6202*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6203*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6204*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6205*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.once*

*Overrides EventEmitter.once*

*Defined in node_@types/node/index.d.ts:6206*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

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

▸ **prependListener**(event: *"drain"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"error"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"finish"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"pipe"*, listener: *`function`*): `this`

▸ **prependListener**(event: *"unpipe"*, listener: *`function`*): `this`

▸ **prependListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6208*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6209*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6210*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6211*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6212*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6213*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependListener*

*Overrides EventEmitter.prependListener*

*Defined in node_@types/node/index.d.ts:6214*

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

▸ **prependOnceListener**(event: *"drain"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"error"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"finish"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"pipe"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: *"unpipe"*, listener: *`function`*): `this`

▸ **prependOnceListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6216*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6217*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6218*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6219*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6220*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6221*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.prependOnceListener*

*Overrides EventEmitter.prependOnceListener*

*Defined in node_@types/node/index.d.ts:6222*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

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
<a id="removeheader"></a>

###  removeHeader

▸ **removeHeader**(name: *`string`*): `void`

*Inherited from OutgoingMessage.removeHeader*

*Defined in node_@types/node/index.d.ts:1160*

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |

**Returns:** `void`

___
<a id="removelistener"></a>

###  removeListener

▸ **removeListener**(event: *"close"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"drain"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"error"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"finish"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"pipe"*, listener: *`function`*): `this`

▸ **removeListener**(event: *"unpipe"*, listener: *`function`*): `this`

▸ **removeListener**(event: * `string` &#124; `symbol`*, listener: *`function`*): `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6224*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "close" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6225*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "drain" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6226*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "error" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6227*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "finish" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6228*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "pipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6229*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event | "unpipe" |
| listener | `function` |

**Returns:** `this`

*Inherited from Writable.removeListener*

*Overrides EventEmitter.removeListener*

*Defined in node_@types/node/index.d.ts:6230*

**Parameters:**

| Param | Type |
| ------ | ------ |
| event |  `string` &#124; `symbol`|
| listener | `function` |

**Returns:** `this`

___
<a id="setdefaultencoding"></a>

###  setDefaultEncoding

▸ **setDefaultEncoding**(encoding: *`string`*): `this`

*Inherited from Writable.setDefaultEncoding*

*Defined in node_@types/node/index.d.ts:6158*

**Parameters:**

| Param | Type |
| ------ | ------ |
| encoding | `string` |

**Returns:** `this`

___
<a id="setheader"></a>

###  setHeader

▸ **setHeader**(name: *`string`*, value: * `number` &#124; `string` &#124; `string`[]*): `void`

*Inherited from OutgoingMessage.setHeader*

*Defined in node_@types/node/index.d.ts:1155*

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |
| value |  `number` &#124; `string` &#124; `string`[]|

**Returns:** `void`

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

▸ **setTimeout**(msecs: *`number`*, callback?: * `undefined` &#124; `function`*): `this`

*Inherited from OutgoingMessage.setTimeout*

*Defined in node_@types/node/index.d.ts:1154*

**Parameters:**

| Param | Type |
| ------ | ------ |
| msecs | `number` |
| `Optional` callback |  `undefined` &#124; `function`|

**Returns:** `this`

___
<a id="uncork"></a>

###  uncork

▸ **uncork**(): `void`

*Inherited from Writable.uncork*

*Defined in node_@types/node/index.d.ts:6163*

**Returns:** `void`

___
<a id="write"></a>

###  write

▸ **write**(chunk: *`any`*, cb?: * `undefined` &#124; `function`*): `boolean`

▸ **write**(chunk: *`any`*, encoding?: * `undefined` &#124; `string`*, cb?: * `undefined` &#124; `function`*): `boolean`

*Inherited from Writable.write*

*Defined in node_@types/node/index.d.ts:6156*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `boolean`

*Inherited from Writable.write*

*Defined in node_@types/node/index.d.ts:6157*

**Parameters:**

| Param | Type |
| ------ | ------ |
| chunk | `any` |
| `Optional` encoding |  `undefined` &#124; `string`|
| `Optional` cb |  `undefined` &#124; `function`|

**Returns:** `boolean`

___
<a id="writecontinue"></a>

###  writeContinue

▸ **writeContinue**(callback?: * `undefined` &#124; `function`*): `void`

*Inherited from ServerResponse.writeContinue*

*Defined in node_@types/node/index.d.ts:1176*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` callback |  `undefined` &#124; `function`|

**Returns:** `void`

___
<a id="writehead"></a>

###  writeHead

▸ **writeHead**(statusCode: *`number`*, reasonPhrase?: * `undefined` &#124; `string`*, headers?: *`OutgoingHttpHeaders`*): `void`

▸ **writeHead**(statusCode: *`number`*, headers?: *`OutgoingHttpHeaders`*): `void`

*Inherited from ServerResponse.writeHead*

*Defined in node_@types/node/index.d.ts:1177*

**Parameters:**

| Param | Type |
| ------ | ------ |
| statusCode | `number` |
| `Optional` reasonPhrase |  `undefined` &#124; `string`|
| `Optional` headers | `OutgoingHttpHeaders` |

**Returns:** `void`

*Inherited from ServerResponse.writeHead*

*Defined in node_@types/node/index.d.ts:1178*

**Parameters:**

| Param | Type |
| ------ | ------ |
| statusCode | `number` |
| `Optional` headers | `OutgoingHttpHeaders` |

**Returns:** `void`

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

