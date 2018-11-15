[ithit.webdav.server](Home) > [IContent](ITHit.WebDAV.Server.IContent)

# Interface: IContent


Base interface for items that have content, like [IFile](ITHit.WebDAV.Server.Class1.IFile).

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

*Defined in IContent.ts:23*


Gets the size of the file content in bytes.


___
<a id="contenttype"></a>

###  contentType

**● contentType**: *`string`*

*Defined in IContent.ts:19*


Gets the media type of the file. The mime-type provided by this property is returned in a Content-Type header with GET request. When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.


___
<a id="etag"></a>

###  etag

**● etag**: *`string`*

*Defined in IContent.ts:30*


Gets entity tag - string that identifies current state of resource's content. More information about etags is available here: [http://en.wikipedia.org/wiki/HTTP\_ETag](http://en.wikipedia.org/wiki/HTTP_ETag) You can return here either cheksum or hash or counter which increases with every modification. This property shall return different value if content changes.


___

## Methods

<a id="read"></a>

###  read

▸ **read**(output: *`ServerResponse`*, startIndex: *`number`*, count: *`number`*): `Promise`<`void`>

*Defined in IContent.ts:42*


Reads the file content from the repository and writes it to the specified stream. Client application can request only a part of a file specifying Range header. Download managers may use this header to download single file using several threads at a time.


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: DavException In other cases.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| output | `ServerResponse` |  Output stream. |
| startIndex | `number` |  The zero-bazed byte offset in file content at which to begin copying bytes to the output stream. |
| count | `number` |  The number of bytes to be written to the output stream. |

**Returns:** `Promise`<`void`>

___
<a id="write"></a>

###  write

▸ **write**(content: *`IncomingMessage`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `Promise`<`boolean`>

*Defined in IContent.ts:56*


Saves the content of the file from the specified stream to the WebDAV repository.


 
 *__exception__*: LockedException The file was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: DavException In other cases.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| content | `IncomingMessage` |  Stream to read the content of the file from. |
| contentType | `string` |  Indicates the media type of the file. |
| startIndex | `number` |  Start offset to which content shall be saved. |
| totalFileSize | `number` |  Entire length of the file. Is is not less then length of @paramref content stream. |

**Returns:** `Promise`<`boolean`>
Boolean value indicating whether entire stream was written. This value is used by engine to take decision whether
autocheckin shall be performed.

___

