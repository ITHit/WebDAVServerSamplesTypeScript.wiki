[ithit.webdav.server](../wiki) > [DavResponse](davresponse)

# Class: DavResponse

Represents HTTP response.
*__remarks__*: Usually you do not have to implement this interfaces if you host your server in ASP.NET/IIS or in HttpListener as [DavContextBase](davcontextbase) provides overloaded constructors optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can implement this interface if you host your server in any other environment and pass it to [DavContextBase](davcontextbase) constructor.

## Hierarchy

**DavResponse**

## Index

### Accessors

* [ContentEncoding](davresponse#contentencoding)
* [ContentLength](davresponse#contentlength)
* [ContentType](davresponse#contenttype)
* [IsClientConnected](davresponse#isclientconnected)
* [OutputStream](davresponse#outputstream)
* [StatusCode](davresponse#statuscode)
* [StatusDescription](davresponse#statusdescription)

### Methods

* [AddHeader](davresponse#addheader)
* [Clear](davresponse#clear)

---

## Accessors

<a id="contentencoding"></a>

###  ContentEncoding

setContentEncoding(value: *`BufferEncoding`*): `any`

*Defined in [Extensibility/DavResponse.ts:39](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L39)*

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

*Defined in [Extensibility/DavResponse.ts:45](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L45)*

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

*Defined in [Extensibility/DavResponse.ts:33](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L33)*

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

*Defined in [Extensibility/DavResponse.ts:69](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L69)*

Gets a valus indicating whether client is still connected.
*__remarks__*: Most probably this property will be refreshed only when some data fails to send to client.

**Returns:** `boolean`

___
<a id="outputstream"></a>

###  OutputStream

getOutputStream(): `Stream`

*Defined in [Extensibility/DavResponse.ts:51](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L51)*

Enables binary output to the outgoing HTTP content body.
*__value__*: An IO {@link System.IO.Stream} representing the raw contents of the outgoing HTTP content body.

**Returns:** `Stream`

___
<a id="statuscode"></a>

###  StatusCode

getStatusCode(): `number`setStatusCode(value: *`number`*): `any`

*Defined in [Extensibility/DavResponse.ts:20](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L20)*

Gets or sets the HTTP status code of the output returned to the client.
*__value__*: An Integer representing the status of the HTTP output returned to the client.

**Returns:** `number`

*Defined in [Extensibility/DavResponse.ts:21](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L21)*

Gets or sets the HTTP status code of the output returned to the client.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `number` |

**Returns:** `any`

___
<a id="statusdescription"></a>

###  StatusDescription

setStatusDescription(value: *`string`*): `any`

*Defined in [Extensibility/DavResponse.ts:27](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L27)*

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

*Defined in [Extensibility/DavResponse.ts:58](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L58)*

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

*Defined in [Extensibility/DavResponse.ts:63](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Extensibility/DavResponse.ts#L63)*

Clears all content output from the buffer stream.

**Returns:** `void`

___

