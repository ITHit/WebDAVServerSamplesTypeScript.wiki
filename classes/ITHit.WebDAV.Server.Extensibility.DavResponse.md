[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [DavResponse](ITHit.WebDAV.Server.Extensibility.DavResponse)

# Class: DavResponse

Represents HTTP response.

#####
*__remarks__*:   

Usually you do not have to implement this class if you host your server in ASP.NET Core, ASP.NET, OWIN or HttpListener. The library provides ready to use WebDAV context, request and response implementrations for each of the ablove environments.

You will derive your class from this class only if you need to host your server in any other environment from listed above and than pass instance of your class into the [DavContextBase](ITHit.WebDAV.Server.DavContextBase) constructor.

## Hierarchy

**DavResponse**

## Index

### Properties

* [contentEncoding](ITHit.WebDAV.Server.Extensibility.DavResponse#contentencoding)
* [contentLength](ITHit.WebDAV.Server.Extensibility.DavResponse#contentlength)
* [contentType](ITHit.WebDAV.Server.Extensibility.DavResponse#contenttype)
* [isClientConnected](ITHit.WebDAV.Server.Extensibility.DavResponse#isclientconnected)
* [outputStream](ITHit.WebDAV.Server.Extensibility.DavResponse#outputstream)
* [statusCode](ITHit.WebDAV.Server.Extensibility.DavResponse#statuscode)
* [statusDescription](ITHit.WebDAV.Server.Extensibility.DavResponse#statusdescription)

### Methods

* [addHeader](ITHit.WebDAV.Server.Extensibility.DavResponse#addheader)
* [clear](ITHit.WebDAV.Server.Extensibility.DavResponse#clear)

---

## Properties

<a id="contentencoding"></a>

###  contentEncoding

**● contentEncoding**: *`BufferEncoding`*

*Defined in Extensibility/DavResponse.d.ts:41*

Sets the HTTP character set of the output stream.

#####

___
<a id="contentlength"></a>

###  contentLength

**● contentLength**: *`number`*

*Defined in Extensibility/DavResponse.d.ts:46*

Sets the content length of the output stream.

#####

___
<a id="contenttype"></a>

###  contentType

**● contentType**: *`string`*

*Defined in Extensibility/DavResponse.d.ts:36*

Sets the HTTP MIME type of the output stream.

#####

___
<a id="isclientconnected"></a>

###  isClientConnected

**● isClientConnected**: *`boolean`*

*Defined in Extensibility/DavResponse.d.ts:57*

Gets a valus indicating whether client is still connected.

#####
*__remarks__*:   
Most probably this property will be refreshed only when some data fails to send to client.

___
<a id="outputstream"></a>

###  outputStream

**● outputStream**: *`any`*

*Defined in Extensibility/DavResponse.d.ts:51*

Enables binary output to the outgoing HTTP content body.

#####

___
<a id="statuscode"></a>

###  statusCode

**● statusCode**: *`number`*

*Defined in Extensibility/DavResponse.d.ts:26*

Gets or sets the HTTP status code of the output returned to the client.

#####

___
<a id="statusdescription"></a>

###  statusDescription

**● statusDescription**: *`string`*

*Defined in Extensibility/DavResponse.d.ts:31*

Sets the HTTP status string of the output returned to the client.

#####

___

## Methods

<a id="addheader"></a>

###  addHeader

▸ **addHeader**(name: *`string`*, value: *`string`*): `void`

*Defined in Extensibility/DavResponse.d.ts:65*

Adds the specified header and value to the HTTP headers for this response.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  The name of the HTTP header to set. |
| value | `string` |  The value for the name header. |

**Returns:** `void`

___
<a id="clear"></a>

###  clear

▸ **clear**(): `void`

*Defined in Extensibility/DavResponse.d.ts:70*

Clears all content output from the buffer stream.

#####

**Returns:** `void`

___

