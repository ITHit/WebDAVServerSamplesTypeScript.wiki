[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [IContent](ITHit.WebDAV.Server.IContent)

# Interface: IContent

Base interface for items that have content, like [IFile](ITHit.WebDAV.Server.Class1.IFile) .

#####

## Hierarchy

**IContent**

↳  [IFile](ITHit.WebDAV.Server.Class1.IFile)

## Index

### Properties

* [contentLength](ITHit.WebDAV.Server.IContent#contentlength)
* [contentType](ITHit.WebDAV.Server.IContent#contenttype)
* [etag](ITHit.WebDAV.Server.IContent#etag)

### Methods

* [read](ITHit.WebDAV.Server.IContent#read)
* [write](ITHit.WebDAV.Server.IContent#write)

---

## Properties

<a id="contentlength"></a>

###  contentLength

**● contentLength**: *`number`*

*Defined in IContent.d.ts:34*

Gets the size of the file content in bytes.

#####
*__remarks__*:   

A value of this property is used when listing folder content (in PROPFIND request) as well as when reading file content (in GET request and HEAD requests).

A value returned by this property must exacly match the ammount of bytes returned by method. Otherwise the file content will be truncated or the GET request will never finish writing output.

___
<a id="contenttype"></a>

###  contentType

**● contentType**: *`string`*

*Defined in IContent.d.ts:28*

Gets the media type of the file.

#####
*__remarks__*:   

The mime-type provided by this property is returned in a Content-Type header with GET request.

When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.

___
<a id="etag"></a>

###  etag

**● etag**: *`string`*

*Defined in IContent.d.ts:47*

Gets entity tag - string that identifies current state of resource's content.

#####
*__remarks__*:   

This property shall return different value if content changes. Typically you will return either file content cheksum or hash or counter which increases with every modification. Change ETag every time a file content is updated in [write](ITHit.WebDAV.Server.IContent#write) method, together with a modification date. Do NOT change ETag when locking/unlocking a file.

Return null to indicate that server doesn't support ETags. Note that many client applications, including Microsoft Office, require ETag for correct functioning.

More information about ETags could be found here: [http://en.wikipedia.org/wiki/HTTP_ETag](http://en.wikipedia.org/wiki/HTTP_ETag).

___

## Methods

<a id="read"></a>

###  read

▸ **read**(output: *`ServerResponse`*, startIndex: *`number`*, count: *`number`*): `Promise`<`void`>

*Defined in IContent.d.ts:68*

Reads the file content from the repository and writes it to the specified stream.

#####
*__remarks__*:   

By default ASP.NET buffers content on server side before sending output. You must turn off buffering to eliminate keeping entire file content in memory before sending: `HttpContext.Current.Response.BufferOutput = false;`

Client application can request only a part of a file specifying **Range** header. Download managers may use this header to download single file using several threads at a time.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| output | `ServerResponse` |  Output stream. |
| startIndex | `number` |  The zero-bazed byte offset in file content at which to begin copying bytes to the output stream. |
| count | `number` |  The number of bytes to be written to the output stream. |

**Returns:** `Promise`<`void`>
.

___
<a id="write"></a>

###  write

▸ **write**(content: *`IncomingMessage`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `Promise`<`boolean`>

*Defined in IContent.d.ts:70*

Result of DocsGenerator activity

**Parameters:**

| Param | Type |
| ------ | ------ |
| content | `IncomingMessage` |
| contentType | `string` |
| startIndex | `number` |
| totalFileSize | `number` |

**Returns:** `Promise`<`boolean`>

___

