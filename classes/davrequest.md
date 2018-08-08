[ithit.webdav.server](../README.md) > [DavRequest](../classes/davrequest.md)

# Class: DavRequest

Represents an incoming HTTP request.
*__remarks__*: 

*__param__*: 

*__see__*: ClientLockTokens property provides access to the lock tokens send by WebDAV client. Before modifying locked WebDAV Class 2 server items you must check if client provided necessary lock token.

*__param__*: Usually you do not have to implement this class if you host your server in ASP.NET/IIS or in HttpListener as there are overloaded constructors of @see DavContextBaseAsync optimized for OWIN, for ASP.NET/IIS and for HttpListener. You can derive your class from this class if you host your server in any other environment and pass it to @see DavContextBaseAsync constructor.

## Hierarchy

**DavRequest**

## Index

### Accessors

* [ApplicationPath](davrequest.md#applicationpath)
* [ClientLockTokens](davrequest.md#clientlocktokens)
* [ContentEncoding](davrequest.md#contentencoding)
* [ContentLength](davrequest.md#contentlength)
* [ContentType](davrequest.md#contenttype)
* [Headers](davrequest.md#headers)
* [HttpMethod](davrequest.md#httpmethod)
* [InputStream](davrequest.md#inputstream)
* [RawUrl](davrequest.md#rawurl)
* [UrlPrefix](davrequest.md#urlprefix)
* [UserAgent](davrequest.md#useragent)

---

## Accessors

<a id="applicationpath"></a>

###  ApplicationPath

getApplicationPath(): `string`

*Defined in [Extensibility/DavRequest.ts:42](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L42)*

Gets virtual application root path on the server.
*__value__*: The virtual path of the current application.

**Returns:** `string`

___
<a id="clientlocktokens"></a>

###  ClientLockTokens

getClientLockTokens(): `IList`<`string`>

*Defined in [Extensibility/DavRequest.ts:97](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L97)*

Gets a list of lock tokens submitted by client.
*__value__*: StringCollection object containing collection of lock tokens submitted by client.

*__remarks__*: ClientLockTokens property provides access to the list of lock tokens submitted by client. These lock tokens were generated during the call to your @see ILockAsync.LockAsync method implementation, associated with the item and returned to client. When WebDAV client is modifying any server item it sends back to server the list of lock tokens. In your WebDAV server Class 2 implementation before modifying any locked items you must check if WebDAV client provided necessary lock token.

**Returns:** `IList`<`string`>

___
<a id="contentencoding"></a>

###  ContentEncoding

getContentEncoding(): `BufferEncoding`

*Defined in [Extensibility/DavRequest.ts:66](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L66)*

Gets the character set of the entity-body.
*__value__*: An Encoding object representing the client's character set.

**Returns:** `BufferEncoding`

___
<a id="contentlength"></a>

###  ContentLength

getContentLength(): `number`

*Defined in [Extensibility/DavRequest.ts:72](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L72)*

Specifies the length, in bytes, of content sent by the client.
*__value__*: The length, in bytes, of content sent by the client.

**Returns:** `number`

___
<a id="contenttype"></a>

###  ContentType

getContentType(): `string`

*Defined in [Extensibility/DavRequest.ts:60](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L60)*

Gets the MIME content type of the incoming request.
*__value__*: A string representing the MIME content type of the incoming request, for example, "text/html".

**Returns:** `string`

___
<a id="headers"></a>

###  Headers

getHeaders(): `IDictionary`<`string`, `string`>

*Defined in [Extensibility/DavRequest.ts:54](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L54)*

Gets a collection of HTTP headers.
*__value__*: A NameValueCollection of headers.

**Returns:** `IDictionary`<`string`, `string`>

___
<a id="httpmethod"></a>

###  HttpMethod

getHttpMethod(): `string`

*Defined in [Extensibility/DavRequest.ts:48](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L48)*

Gets the HTTP method specified by the client.
*__value__*: A String that contains the method used in the request.

**Returns:** `string`

___
<a id="inputstream"></a>

###  InputStream

getInputStream(): `ReadWriteStream`

*Defined in [Extensibility/DavRequest.ts:78](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L78)*

Gets the contents of the incoming HTTP entity body.
*__value__*: A Stream object representing the contents of the incoming HTTP content body.

**Returns:** `ReadWriteStream`

___
<a id="rawurl"></a>

###  RawUrl

getRawUrl(): `string`

*Defined in [Extensibility/DavRequest.ts:30](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L30)*

Gets information about the URL of the current request.
*__value__*: Url, like /somefolder/?query

**Returns:** `string`

___
<a id="urlprefix"></a>

###  UrlPrefix

getUrlPrefix(): `string`

*Defined in [Extensibility/DavRequest.ts:36](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L36)*

Gets concatenated request scheme, host and port, like: [http://www.ithit.com:8080](http://www.ithit.com:8080)
*__value__*: Concatenated scheme, host and port.

**Returns:** `string`

___
<a id="useragent"></a>

###  UserAgent

getUserAgent(): `string`

*Defined in [Extensibility/DavRequest.ts:84](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/Extensibility/DavRequest.ts#L84)*

Gets the User-Agent header.
*__value__*: A string representing User-Agent header.

**Returns:** `string`

___

