[ithit.webdav.server](../README.md) > [DavResponse](../classes/davresponse.md)

# Class: DavResponse

Represents HTTP response.
*__remarks__*: Usually you do not have to implement this interfaces if you host your server in ASP.NET/IIS or in HttpListener as @see DavContextBase provides overloaded constructors optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can implement this interface if you host your server in any other environment and pass it to @see DavContextBase constructor.

## Hierarchy

**DavResponse**

## Index

### Accessors

* [ContentEncoding](davresponse.md#contentencoding)
* [ContentLength](davresponse.md#contentlength)
* [ContentType](davresponse.md#contenttype)
* [IsClientConnected](davresponse.md#isclientconnected)
* [OutputStream](davresponse.md#outputstream)
* [StatusCode](davresponse.md#statuscode)
* [StatusDescription](davresponse.md#statusdescription)

### Methods

* [AddHeader](davresponse.md#addheader)
* [Clear](davresponse.md#clear)

---

## Accessors

<a id="contentencoding"></a>

###  ContentEncoding

setContentEncoding(value: *`BufferEncoding`*): `any`

*Defined in Extensibility/DavResponse.ts:39*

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

*Defined in Extensibility/DavResponse.ts:45*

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

*Defined in Extensibility/DavResponse.ts:33*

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

*Defined in Extensibility/DavResponse.ts:69*

Gets a valus indicating whether client is still connected.
*__remarks__*: Most probably this property will be refreshed only when some data fails to send to client.

**Returns:** `boolean`

___
<a id="outputstream"></a>

###  OutputStream

getOutputStream(): `Stream`

*Defined in Extensibility/DavResponse.ts:51*

Enables binary output to the outgoing HTTP content body.
*__value__*: An IO @see System.IO.Stream representing the raw contents of the outgoing HTTP content body.

**Returns:** `Stream`

___
<a id="statuscode"></a>

###  StatusCode

getStatusCode(): `number`setStatusCode(value: *`number`*): `any`

*Defined in Extensibility/DavResponse.ts:20*

Gets or sets the HTTP status code of the output returned to the client.
*__value__*: An Integer representing the status of the HTTP output returned to the client.

**Returns:** `number`

*Defined in Extensibility/DavResponse.ts:21*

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

*Defined in Extensibility/DavResponse.ts:27*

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

*Defined in Extensibility/DavResponse.ts:58*

Adds the specified header and value to the HTTP headers for this response.

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |
| value | `string` |

**Returns:** `void`

___
<a id="clear"></a>

### `<Abstract>` Clear

▸ **Clear**(): `void`

*Defined in Extensibility/DavResponse.ts:63*

Clears all content output from the buffer stream.

**Returns:** `void`

___

