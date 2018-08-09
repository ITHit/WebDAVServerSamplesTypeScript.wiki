[ithit.webdav.server](../wiki) > [IFileAsync](ifileasync)

# Interface: IFileAsync

Represents a file in the WebDAV repository.
*__remarks__*: This interface represents a file in a repository. This is a marker interface derived from {@link IContentAsync} and [IHierarchyItemAsync](ihierarchyitemasync) , it does not add any additional properties or methods. {@link IContentAsync#ContentType} property must return the MIME type of the file.

## Hierarchy

 [IHierarchyItemAsync](ihierarchyitemasync)

 [IContent](icontent)

**↳ IFileAsync**

## Index

### Properties

* [ContentLength](ifileasync#contentlength)
* [ContentType](ifileasync#contenttype)
* [Created](ifileasync#created)
* [Etag](ifileasync#etag)
* [Modified](ifileasync#modified)
* [Name](ifileasync#name)
* [Path](ifileasync#path)

### Methods

* [CopyToAsync](ifileasync#copytoasync)
* [DeleteAsync](ifileasync#deleteasync)
* [GetPropertiesAsync](ifileasync#getpropertiesasync)
* [GetPropertyNamesAsync](ifileasync#getpropertynamesasync)
* [MoveToAsync](ifileasync#movetoasync)
* [Read](ifileasync#read)
* [UpdatePropertiesAsync](ifileasync#updatepropertiesasync)
* [Write](ifileasync#write)

---

## Properties

<a id="contentlength"></a>

###  ContentLength

**● ContentLength**: *`number`*

*Inherited from [IContent](icontent).[ContentLength](icontent#contentlength)*

*Defined in [IContent.ts:23](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IContent.ts#L23)*

Gets the size of the file content in bytes.
*__returns__*: Length of the file content in bytes.

___
<a id="contenttype"></a>

###  ContentType

**● ContentType**: *`string`*

*Inherited from [IContent](icontent).[ContentType](icontent#contenttype)*

*Defined in [IContent.ts:18](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IContent.ts#L18)*

Gets the media type of the file. The mime-type provided by this property is returned in a Content-Type header with GET request. When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.
*__returns__*: The MIME type of the file.

___
<a id="created"></a>

###  Created

**● Created**: *`Date`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[Created](ihierarchyitemasync#created)*

*Defined in [IHierarchyItem.ts:27](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L27)*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

___
<a id="etag"></a>

###  Etag

**● Etag**: *`string`*

*Inherited from [IContent](icontent).[Etag](icontent#etag)*

*Defined in [IContent.ts:74](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IContent.ts#L74)*

Gets entity tag - string that identifies current state of resource's content. More information about etags is available here: [http://en.wikipedia.org/wiki/HTTP_ETag](http://en.wikipedia.org/wiki/HTTP_ETag) You can return here either cheksum or hash or counter which increases with every modification. This property shall return different value if content changes.
*__returns__*: null to indicate that server doesn't support etags.

___
<a id="modified"></a>

###  Modified

**● Modified**: *`Date`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[Modified](ihierarchyitemasync#modified)*

*Defined in [IHierarchyItem.ts:34](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L34)*

Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).
*__remarks__*: Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.

___
<a id="name"></a>

###  Name

**● Name**: *`string`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[Name](ihierarchyitemasync#name)*

*Defined in [IHierarchyItem.ts:22](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L22)*

Gets the name of the item in repository.

___
<a id="path"></a>

###  Path

**● Path**: *`string`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[Path](ihierarchyitemasync#path)*

*Defined in [IHierarchyItem.ts:166](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L166)*

Unique item path in the repository relative to storage root.
*__remarks__*: The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call {@link DavRequest#ApplicationPath} property and attach it to url returned by [Path](ifileasync#path) property.

*__remarks__*: Every part of the path (between '/' characters) shall be encoded,

*__property__*: String representing relative item path in the repository.

___

## Methods

<a id="copytoasync"></a>

###  CopyToAsync

▸ **CopyToAsync**(destFolder: *[IItemCollectionAsync](iitemcollectionasync)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[CopyToAsync](ihierarchyitemasync#copytoasync)*

*Defined in [IHierarchyItem.ts:59](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L59)*

Creates a copy of this item with a new name in the destination folder.
*__exception__*: LockedException Destination item was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is {@link DavStatus#CONFLICT} if destination folder doesn't exist.

*__remarks__*: If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error @paramref multistatus container.

*__remarks__*: A CopyToAsync method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollectionAsync](iitemcollectionasync) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException#AddInnerException(string, DavException)} . |

**Returns:** `Promise`<`any`>

___
<a id="deleteasync"></a>

###  DeleteAsync

▸ **DeleteAsync**(multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[DeleteAsync](ihierarchyitemasync#deleteasync)*

*Defined in [IHierarchyItem.ts:95](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L95)*

Deletes this item.
*__exception__*: LockedException This item or its parent was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is {@link DavStatus#CONFLICT} if destination folder doesn't exist.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| multistatus | `Error` |  If some items fail to delete but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException#AddInnerException(string,DavException)} . |

**Returns:** `Promise`<`any`>

___
<a id="getpropertiesasync"></a>

###  GetPropertiesAsync

▸ **GetPropertiesAsync**(props: *`Array`<[PropertyName](propertyname)>*, allprop: *`boolean`*): `Promise`<[PropertyValue](propertyvalue)>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[GetPropertiesAsync](ihierarchyitemasync#getpropertiesasync)*

*Defined in [IHierarchyItem.ts:107](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L107)*

Gets values of all properties or selected properties for this item.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| props | `Array`<[PropertyName](propertyname)> |  with property names which values are requested by WebDAV client. If a property does not exist for this hierarchy item then the property value shall not be returned. |
| allprop | `boolean` |  If it is true it means that besides properties listed in @paramref props you need to return all properties you think may be useful to client. |

**Returns:** `Promise`<[PropertyValue](propertyvalue)>
Enumerable with property values.

___
<a id="getpropertynamesasync"></a>

###  GetPropertyNamesAsync

▸ **GetPropertyNamesAsync**(): `Promise`<[PropertyName](propertyname)>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[GetPropertyNamesAsync](ihierarchyitemasync#getpropertynamesasync)*

*Defined in [IHierarchyItem.ts:115](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L115)*

Gets names of all properties for this item.
*__remarks__*: Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.

**Returns:** `Promise`<[PropertyName](propertyname)>
Enumerable with available property names.

___
<a id="movetoasync"></a>

###  MoveToAsync

▸ **MoveToAsync**(destFolder: *[IItemCollectionAsync](iitemcollectionasync)*, destName: *`string`*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[MoveToAsync](ihierarchyitemasync#movetoasync)*

*Defined in [IHierarchyItem.ts:79](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L79)*

Moves this item to the destination folder under a new name.
*__exception__*: LockedException The source or the destination item was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is {@link DavStatus#CONFLICT} if destination folder doesn't exist.

*__remarks__*: If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollectionAsync](iitemcollectionasync) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException#AddInnerException(string,DavException)} . |

**Returns:** `Promise`<`any`>

___
<a id="read"></a>

###  Read

▸ **Read**(output: *`ReadableStream`*, startIndex: *`number`*, count: *`number`*): `Promise`<`any`>

*Inherited from [IContent](icontent).[Read](icontent#read)*

*Defined in [IContent.ts:37](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IContent.ts#L37)*

Reads the file content from the repository and writes it to the specified stream. By default ASP.NET buffers content on server side before sending output. You must turn off buffering to eliminate keeping entire file content in memory before sending: Client application can request only a part of a file specifying @b Range header. Download managers may use this header to download single file using several threads at a time.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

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

▸ **UpdatePropertiesAsync**(setProps: *`Array`<[PropertyValue](propertyvalue)>*, delProps: *`Array`<[PropertyName](propertyname)>*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync).[UpdatePropertiesAsync](ihierarchyitemasync#updatepropertiesasync)*

*Defined in [IHierarchyItem.ts:153](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IHierarchyItem.ts#L153)*

Adds, modifies and removes properties for this item.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: LockedException This item was locked and client did not provide lock token.

*__exception__*: MultistatusException The exception shall contain statuses for all properties that failed to update. Typical property error statuses:

*   {@link DavStatus#CONFLICT} - the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties.
*   {@link DavStatus#FAILED_DEPENDENCY} - indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.

*__exception__*: DavException In other cases.

*__remarks__*: In your [UpdatePropertiesAsync](ifileasync#updatepropertiesasync) implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   {@link IAclHierarchyItemAsync#SetOwnerAsync(IPrincipalAsync)}
*   {@link IAclHierarchyItemAsync#SetGroupAsync(IPrincipalAsync)}
*   {@link IVersionableItemAsync#SetAutoVersionAsync(AutoVersion)}
*   {@link IDeltaVItemAsync#SetCommentAsync(string)}
*   {@link IDeltaVItemAsync#SetCreatorDisplayNameAsync(string)}
*   {@link IPrincipalAsync#SetGroupMembersAsync(IList{IPrincipalAsync})}
*   {@link IHierarchyItemAsync#UpdatePropertiesAsync(IList, IList, MultistatusException)} Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status {@link DavStatus#FAILED_DEPENDENCY}

*__remarks__*: The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in {@link DavContextBaseAsync#BeforeResponseAsync} .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| setProps | `Array`<[PropertyValue](propertyvalue)> |  List of properties to be set. |
| delProps | `Array`<[PropertyName](propertyname)> |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | `Error` |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in {@link DavContextBaseAsync#BeforeResponseAsync} , add information about the error into @paramref multistatus using {@link MultistatusException#AddInnerException(string,PropertyName,DavException)} . In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `Promise`<`any`>

___
<a id="write"></a>

###  Write

▸ **Write**(content: *`WriteStream`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `Promise`<`boolean`>

*Inherited from [IContent](icontent).[Write](icontent#write)*

*Defined in [IContent.ts:66](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/IContent.ts#L66)*

Saves the content of the file from the specified stream to the WebDAV repository.
*__exception__*: LockedException The file was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: DavException In other cases.

*__desc__*: IIS and ASP.NET does not support files upload larger than 2Gb. If you need to upload files larger than 2Gb you must develop HttpListener-based WebDAV server or implement resumable upload interfaces. If you are creating HttpHandler-based WebDAV server you must specify the file maximum upload size in web.config of your web application. By default maximum upload size is set to 4096 KB (4 MB) by ASP.NET. This limit is used to prevent denial of service attacks caused by users posting large files to the server. To increase the upload limit add <httpRuntime> section to your web application web.config file and specify the limit in kilobytes

*__desc__*: When client uploads file to IIS, ASP.NET first creates the file in a the temporary upload directory. Only when the entire file is uploaded to server you can read its content from stream. By default ASP.NET uploads files to @b %FrameworkInstallLocation%\\Temporary ASP.NET Files folder. You must make sure you have enough disk space to keep temporary files uploaded to your server. To change this folder location add the following section to your web.config file

*__desc__*: To avoid temporary file creation and pass content directly to engine set the {@link ResumableUpload#PutUploadProgressAndResumeModule} module in your web.config file. Unlike IIS/ASP.NET, HttpListener-based server does not create any temporary files when handling uploads.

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

