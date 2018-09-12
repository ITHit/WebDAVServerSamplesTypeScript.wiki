[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Extensibility](ITHit.WebDAV.Server.Extensibility) > [DavRequest](ITHit.WebDAV.Server.Extensibility.DavRequest)

# Class: DavRequest

Represents an incoming HTTP request.

#####
*__description__*:   

[clientLockTokens](ITHit.WebDAV.Server.Extensibility.DavRequest#clientlocktokens) property provides access to the lock tokens send by WebDAV client. Before modifying locked WebDAV Class 2 server items you must check if client provided necessary lock token.

Usually you do not have to implement this class if you host your server in ASP.NET Core, ASP.NET, OWIN or HttpListener. The library provides ready to use WebDAV context, request and response implementrations for each of the ablove environments.

You will derive your class from this class only if you need to host your server in any other environment from listed above and than pass instance of your class into the [DavContextBase](ITHit.WebDAV.Server.DavContextBase) constructor.

## Hierarchy

**DavRequest**

## Index

### Properties

* [applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath)
* [clientLockTokens](ITHit.WebDAV.Server.Extensibility.DavRequest#clientlocktokens)
* [contentEncoding](ITHit.WebDAV.Server.Extensibility.DavRequest#contentencoding)
* [contentLength](ITHit.WebDAV.Server.Extensibility.DavRequest#contentlength)
* [contentType](ITHit.WebDAV.Server.Extensibility.DavRequest#contenttype)
* [headers](ITHit.WebDAV.Server.Extensibility.DavRequest#headers)
* [httpMethod](ITHit.WebDAV.Server.Extensibility.DavRequest#httpmethod)
* [inputStream](ITHit.WebDAV.Server.Extensibility.DavRequest#inputstream)
* [rawUrl](ITHit.WebDAV.Server.Extensibility.DavRequest#rawurl)
* [urlPrefix](ITHit.WebDAV.Server.Extensibility.DavRequest#urlprefix)
* [userAgent](ITHit.WebDAV.Server.Extensibility.DavRequest#useragent)

---

## Properties

<a id="applicationpath"></a>

###  applicationPath

**● applicationPath**: *`string`*

*Defined in Extensibility/DavRequest.d.ts:24*

Gets virtual application root path on the server.

#####

___
<a id="clientlocktokens"></a>

###  clientLockTokens

**● clientLockTokens**: *`string`[]*

*Defined in Extensibility/DavRequest.d.ts:66*

Gets a list of lock tokens submitted by the client.

#####
*__description__*:   
ClientLockTokens property provides access to the list of lock tokens submitted by the client. These lock tokens were generated during the call to your [ILock.lock](ITHit.WebDAV.Server.Class2.ILock#lock) method implementation, associated with the item and returned to client. When WebDAV client is modifying any server item it sends back to server the list of lock tokens. In your WebDAV server Class 2 implementation before modifying any locked items you must check if WebDAV client provided necessary lock token.

___
<a id="contentencoding"></a>

###  contentEncoding

**● contentEncoding**: *`any`*

*Defined in Extensibility/DavRequest.d.ts:44*

Gets the character set of the entity-body.

#####

___
<a id="contentlength"></a>

###  contentLength

**● contentLength**: *`number`*

*Defined in Extensibility/DavRequest.d.ts:49*

Specifies the length, in bytes, of content sent by the client.

#####

___
<a id="contenttype"></a>

###  contentType

**● contentType**: *`string`*

*Defined in Extensibility/DavRequest.d.ts:39*

Gets the MIME content type of the incoming request.

#####

___
<a id="headers"></a>

###  headers

**● headers**: *`object`*

*Defined in Extensibility/DavRequest.d.ts:34*

Gets a collection of HTTP headers.

#####

#### Type declaration

[key: `string`]: `string`

___
<a id="httpmethod"></a>

###  httpMethod

**● httpMethod**: *`string`*

*Defined in Extensibility/DavRequest.d.ts:29*

Gets the HTTP method specified by the client.

#####

___
<a id="inputstream"></a>

###  inputStream

**● inputStream**: *`any`*

*Defined in Extensibility/DavRequest.d.ts:54*

Gets the contents of the incoming HTTP entity body.

#####

___
<a id="rawurl"></a>

###  rawUrl

**● rawUrl**: *`string`*

*Defined in Extensibility/DavRequest.d.ts:14*

Gets information about the URL of the current request.

#####

___
<a id="urlprefix"></a>

###  urlPrefix

**● urlPrefix**: *`string`*

*Defined in Extensibility/DavRequest.d.ts:19*

Gets concatenated request scheme, host and port, like: [http://www.ithit.com:8080](http://www.ithit.com:8080)

#####

___
<a id="useragent"></a>

###  userAgent

**● userAgent**: *`string`*

*Defined in Extensibility/DavRequest.d.ts:59*

Gets the User-Agent header.

#####

___

