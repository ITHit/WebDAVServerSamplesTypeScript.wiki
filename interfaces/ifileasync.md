[ithit.webdav.server](../README.md) > [IFileAsync](../interfaces/ifileasync.md)

# Interface: IFileAsync

Represents a file in the WebDAV repository.
*__remarks__*: This interface represents a file in a repository. This is a marker interface derived from @see IContentAsync and @see IHierarchyItemAsync , it does not add any additional properties or methods.

*__see__*: IContentAsync.ContentType property must return the MIME type of the file.

## Hierarchy

 [IHierarchyItemAsync](ihierarchyitemasync.md)

 [IContent](icontent.md)

**↳ IFileAsync**

## Index

### Properties

* [ContentLength](ifileasync.md#contentlength)
* [ContentType](ifileasync.md#contenttype)
* [Created](ifileasync.md#created)
* [Etag](ifileasync.md#etag)
* [Modified](ifileasync.md#modified)
* [Name](ifileasync.md#name)
* [Path](ifileasync.md#path)

### Methods

* [CopyToAsync](ifileasync.md#copytoasync)
* [DeleteAsync](ifileasync.md#deleteasync)
* [GetPropertiesAsync](ifileasync.md#getpropertiesasync)
* [GetPropertyNamesAsync](ifileasync.md#getpropertynamesasync)
* [MoveToAsync](ifileasync.md#movetoasync)
* [Read](ifileasync.md#read)
* [UpdatePropertiesAsync](ifileasync.md#updatepropertiesasync)
* [Write](ifileasync.md#write)

---

## Properties

<a id="contentlength"></a>

###  ContentLength

**● ContentLength**: *`number`*

*Inherited from [IContent](icontent.md).[ContentLength](icontent.md#contentlength)*

*Defined in [IContent.ts:23](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/IContent.ts#L23)*

Gets the size of the file content in bytes.
*__returns__*: Length of the file content in bytes.

___
<a id="contenttype"></a>

###  ContentType

**● ContentType**: *`string`*

*Inherited from [IContent](icontent.md).[ContentType](icontent.md#contenttype)*

*Defined in [IContent.ts:18](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/IContent.ts#L18)*

Gets the media type of the file. The mime-type provided by this property is returned in a Content-Type header with GET request. When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.
*__returns__*: The MIME type of the file.

___
<a id="created"></a>

###  Created

**● Created**: *`Date`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Created](ihierarchyitemasync.md#created)*

*Defined in IHierarchyItem.ts:27*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

___
<a id="etag"></a>

###  Etag

**● Etag**: *`string`*

*Inherited from [IContent](icontent.md).[Etag](icontent.md#etag)*

*Defined in [IContent.ts:93](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/IContent.ts#L93)*

Gets entity tag - string that identifies current state of resource's content. More information about etags is available here: [http://en.wikipedia.org/wiki/HTTP_ETag](http://en.wikipedia.org/wiki/HTTP_ETag) You can return here either cheksum or hash or counter which increases with every modification. This property shall return different value if content changes.
*__returns__*: null to indicate that server doesn't support etags.

___
<a id="modified"></a>

###  Modified

**● Modified**: *`Date`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Modified](ihierarchyitemasync.md#modified)*

*Defined in IHierarchyItem.ts:34*

Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).
*__remarks__*: Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.

___
<a id="name"></a>

###  Name

**● Name**: *`string`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Name](ihierarchyitemasync.md#name)*

*Defined in IHierarchyItem.ts:22*

Gets the name of the item in repository.

___
<a id="path"></a>

###  Path

**● Path**: *`string`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Path](ihierarchyitemasync.md#path)*

*Defined in IHierarchyItem.ts:172*

Unique item path in the repository relative to storage root.
*__remarks__*: The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call @see DavRequest.ApplicationPath property and attach it to url returned by @see Path property.

*__remarks__*: Every part of the path (between '/' characters) shall be encoded, for example using @see EncodeUtil .

*__remarks__*: Examples:

*   @description File: myfolder/my%20doc.docx
*   @description Folder: myfolder/folder/
*   @description History item: myfolder/mydoc.docx?history
*   @description Version: myfolder/mydoc.docx?version=5

*__property__*: String representing relative item path in the repository.

___

## Methods

<a id="copytoasync"></a>

###  CopyToAsync

▸ **CopyToAsync**(destFolder: *[IItemCollectionAsync](iitemcollectionasync.md)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[CopyToAsync](ihierarchyitemasync.md#copytoasync)*

*Defined in IHierarchyItem.ts:59*

Creates a copy of this item with a new name in the destination folder.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

*__exception__*: {LockedException} Destination item was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {MultistatusException} Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: {DavException} In other cases. Possible status value is @see DavStatus.CONFLICT if destination folder doesn't exist.

*__remarks__*: If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error @paramref multistatus container.

*__remarks__*: A CopyToAsync method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.

**Parameters:**

| Param | Type |
| ------ | ------ |
| destFolder | [IItemCollectionAsync](iitemcollectionasync.md) |
| destName | `string` |
| deep | `boolean` |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="deleteasync"></a>

###  DeleteAsync

▸ **DeleteAsync**(multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[DeleteAsync](ihierarchyitemasync.md#deleteasync)*

*Defined in IHierarchyItem.ts:95*

Deletes this item.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

*__exception__*: {LockedException} This item or its parent was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {MultistatusException} Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: {DavException} In other cases. Possible status value is @see DavStatus.CONFLICT if destination folder doesn't exist.

**Parameters:**

| Param | Type |
| ------ | ------ |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="getpropertiesasync"></a>

###  GetPropertiesAsync

▸ **GetPropertiesAsync**(props: *`Array`<[PropertyName](../classes/propertyname.md)>*, allprop: *`boolean`*): `Promise`<[PropertyValue](../classes/propertyvalue.md)>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[GetPropertiesAsync](ihierarchyitemasync.md#getpropertiesasync)*

*Defined in IHierarchyItem.ts:107*

Gets values of all properties or selected properties for this item.
*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {DavException} In other cases.

**Parameters:**

| Param | Type |
| ------ | ------ |
| props | `Array`<[PropertyName](../classes/propertyname.md)> |
| allprop | `boolean` |

**Returns:** `Promise`<[PropertyValue](../classes/propertyvalue.md)>
Enumerable with property values.

___
<a id="getpropertynamesasync"></a>

###  GetPropertyNamesAsync

▸ **GetPropertyNamesAsync**(): `Promise`<[PropertyName](../classes/propertyname.md)>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[GetPropertyNamesAsync](ihierarchyitemasync.md#getpropertynamesasync)*

*Defined in IHierarchyItem.ts:115*

Gets names of all properties for this item.
*__remarks__*: Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.

**Returns:** `Promise`<[PropertyName](../classes/propertyname.md)>
Enumerable with available property names.

___
<a id="movetoasync"></a>

###  MoveToAsync

▸ **MoveToAsync**(destFolder: *[IItemCollectionAsync](iitemcollectionasync.md)*, destName: *`string`*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[MoveToAsync](ihierarchyitemasync.md#movetoasync)*

*Defined in IHierarchyItem.ts:79*

Moves this item to the destination folder under a new name.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

*__exception__*: {LockedException} The source or the destination item was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {MultistatusException} Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: {DavException} In other cases. Possible status value is @see DavStatus.CONFLICT if destination folder doesn't exist.

*__remarks__*: If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.

**Parameters:**

| Param | Type |
| ------ | ------ |
| destFolder | [IItemCollectionAsync](iitemcollectionasync.md) |
| destName | `string` |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="read"></a>

###  Read

▸ **Read**(output: *`ReadableStream`*, startIndex: *`number`*, count: *`number`*): `Promise`<`any`>

*Inherited from [IContent](icontent.md).[Read](icontent.md#read)*

*Defined in [IContent.ts:38](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/IContent.ts#L38)*

Reads the file content from the repository and writes it to the specified stream. By default ASP.NET buffers content on server side before sending output. You must turn off buffering to eliminate keeping entire file content in memory before sending: Client application can request only a part of a file specifying @b Range header. Download managers may use this header to download single file using several threads at a time.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

*__example__*: HttpContext.Current.Response.BufferOutput = false;

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| output | `ReadableStream` |  Output stream. |
| startIndex | `number` |  The zero-bazed byte offset in file content at which to begin copying bytes to the output stream. |
| count | `number` |  The number of bytes to be written to the output stream. |

**Returns:** `Promise`<`any`>

___
<a id="updatepropertiesasync"></a>

###  UpdatePropertiesAsync

▸ **UpdatePropertiesAsync**(setProps: *`Array`<[PropertyValue](../classes/propertyvalue.md)>*, delProps: *`Array`<[PropertyName](../classes/propertyname.md)>*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[UpdatePropertiesAsync](ihierarchyitemasync.md#updatepropertiesasync)*

*Defined in IHierarchyItem.ts:153*

Adds, modifies and removes properties for this item.
*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {LockedException} This item was locked and client did not provide lock token.

*__exception__*: {MultistatusException} The exception shall contain statuses for all properties that failed to update. Typical property error statuses:

*   @see DavStatus.CONFLICT - the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties.
*   @see DavStatus.FAILED_DEPENDENCY - indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.

*__exception__*: {DavException} In other cases.

*__remarks__*: In your @see UpdatePropertiesAsync implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   @see IAclHierarchyItemAsync.SetOwnerAsync(IPrincipalAsync)
*   @see IAclHierarchyItemAsync.SetGroupAsync(IPrincipalAsync)
*   @see IVersionableItemAsync.SetAutoVersionAsync(AutoVersion)
*   @see IDeltaVItemAsync.SetCommentAsync(string)
*   @see IDeltaVItemAsync.SetCreatorDisplayNameAsync(string)
*   @see IPrincipalAsync.SetGroupMembersAsync(IList{IPrincipalAsync})
*   @see IHierarchyItemAsync.UpdatePropertiesAsync(IList{PropertyValue}, IList{PropertyName}, MultistatusException) Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status @see DavStatus.FAILED_DEPENDENCY

*__remarks__*: The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in @see DavContextBaseAsync.BeforeResponseAsync .

**Parameters:**

| Param | Type |
| ------ | ------ |
| setProps | `Array`<[PropertyValue](../classes/propertyvalue.md)> |
| delProps | `Array`<[PropertyName](../classes/propertyname.md)> |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="write"></a>

###  Write

▸ **Write**(content: *`WriteStream`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `Promise`<`boolean`>

*Inherited from [IContent](icontent.md).[Write](icontent.md#write)*

*Defined in [IContent.ts:85](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/IContent.ts#L85)*

Saves the content of the file from the specified stream to the WebDAV repository.
*__exception__*: {LockedException} The file was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {DavException} In other cases.

*__desc__*: IIS and ASP.NET does not support files upload larger than 2Gb. If you need to upload files larger than 2Gb you must develop HttpListener-based WebDAV server or implement resumable upload interfaces. If you are creating HttpHandler-based WebDAV server you must specify the file maximum upload size in web.config of your web application. By default maximum upload size is set to 4096 KB (4 MB) by ASP.NET. This limit is used to prevent denial of service attacks caused by users posting large files to the server. To increase the upload limit add <httpRuntime> section to your web application web.config file and specify the limit in kilobytes:

*__example__*: <!\[CDATA\[

*__example__*:   <configuration>

*__example__*:     <system.web>

*__example__*:       ...

*__example__*:       <httpRuntime maxRequestLength="2097151" /> //2Gb

*__example__*:       ...

*__example__*:     </system.web>

*__example__*:   </configuration>

*__example__*: \]\]>

*__desc__*: When client uploads file to IIS, ASP.NET first creates the file in a the temporary upload directory. Only when the entire file is uploaded to server you can read its content from stream. By default ASP.NET uploads files to @b %FrameworkInstallLocation%\\Temporary ASP.NET Files folder. You must make sure you have enough disk space to keep temporary files uploaded to your server. To change this folder location add the following section to your web.config file:.

*__example__*: <!\[CDATA\[

*__example__*:   <configuration>

*__example__*:     <system.web>

*__example__*:       ...

*__example__*:       <compilation tempDirectory="temporary files directory" />

*__example__*:       ...

*__example__*:     </system.web>

*__example__*:   </configuration>

*__example__*: \]\]>

*__desc__*: To avoid temporary file creation and pass content directly to engine set the @see ITHit.WebDAV.Server.ResumableUpload.PutUploadProgressAndResumeModule module in your web.config file. Unlike IIS/ASP.NET, HttpListener-based server does not create any temporary files when handling uploads.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| content | `WriteStream` |  Stream to read the content of the file from. |
| contentType | `string` |  Indicates the media type of the file. |
| startIndex | `number` |  Start offset to which content shall be saved. |
| totalFileSize | `number` |  Entire length of the file. Is is not less then length of @paramref content stream. |

**Returns:** `Promise`<`boolean`>
Boolean value indicating whether entire stream was written. This value is used by engine to take decision whether autocheckin shall be performed.

___

