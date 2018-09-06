[ithit.webdav.server](../wiki) > [L:](l_) > [IFile](l_.ifile)

# Interface: IFile

Represents a file in the WebDAV repository.
*__remarks__*: This interface represents a file in a repository. This is a marker interface derived from [IContent](l_.icontent) and [IHierarchyItem](l_.ihierarchyitem) , it does not add any additional properties or methods. [IContent.ContentType](l_.icontent#contenttype) property must return the MIME type of the file.

## Hierarchy

 [IHierarchyItem](l_.ihierarchyitem)

 [IContent](l_.icontent)

**↳ IFile**

## Index

### Properties

* [ContentLength](l_.ifile#contentlength)
* [ContentType](l_.ifile#contenttype)
* [Created](l_.ifile#created)
* [Etag](l_.ifile#etag)
* [Modified](l_.ifile#modified)
* [Name](l_.ifile#name)
* [Path](l_.ifile#path)

### Methods

* [CopyTo](l_.ifile#copyto)
* [Delete](l_.ifile#delete)
* [GetProperties](l_.ifile#getproperties)
* [GetPropertyNames](l_.ifile#getpropertynames)
* [MoveTo](l_.ifile#moveto)
* [Read](l_.ifile#read)
* [UpdateProperties](l_.ifile#updateproperties)
* [Write](l_.ifile#write)

---

## Properties

<a id="contentlength"></a>

###  ContentLength

**● ContentLength**: *`number`*

*Inherited from [IContent](l_.icontent).[ContentLength](l_.icontent#contentlength)*

*Defined in IContent.ts:23*

Gets the size of the file content in bytes.
*__returns__*: Length of the file content in bytes.

___
<a id="contenttype"></a>

###  ContentType

**● ContentType**: *`string`*

*Inherited from [IContent](l_.icontent).[ContentType](l_.icontent#contenttype)*

*Defined in IContent.ts:18*

Gets the media type of the file. The mime-type provided by this property is returned in a Content-Type header with GET request. When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.
*__returns__*: The MIME type of the file.

___
<a id="created"></a>

###  Created

**● Created**: *`Date`*

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[Created](l_.ihierarchyitem#created)*

*Defined in IHierarchyItem.ts:29*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

___
<a id="etag"></a>

###  Etag

**● Etag**: *`string`*

*Inherited from [IContent](l_.icontent).[Etag](l_.icontent#etag)*

*Defined in IContent.ts:74*

Gets entity tag - string that identifies current state of resource's content. More information about etags is available here: [http://en.wikipedia.org/wiki/HTTP_ETag](http://en.wikipedia.org/wiki/HTTP_ETag) You can return here either cheksum or hash or counter which increases with every modification. This property shall return different value if content changes.
*__returns__*: null to indicate that server doesn't support etags.

___
<a id="modified"></a>

###  Modified

**● Modified**: *`Date`*

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[Modified](l_.ihierarchyitem#modified)*

*Defined in IHierarchyItem.ts:36*

Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).
*__remarks__*: Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.

___
<a id="name"></a>

###  Name

**● Name**: *`string`*

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[Name](l_.ihierarchyitem#name)*

*Defined in IHierarchyItem.ts:24*

Gets the name of the item in repository.

___
<a id="path"></a>

###  Path

**● Path**: *`string`*

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[Path](l_.ihierarchyitem#path)*

*Defined in IHierarchyItem.ts:168*

Unique item path in the repository relative to storage root.
*__remarks__*: The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.ApplicationPath](l_.davrequest#applicationpath) property and attach it to url returned by [Path](l_.ifile#path) property.

*__remarks__*: Every part of the path (between '/' characters) shall be encoded,

*__property__*: String representing relative item path in the repository.

___

## Methods

<a id="copyto"></a>

###  CopyTo

▸ **CopyTo**(destFolder: *[IItemCollection](l_.iitemcollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[CopyTo](l_.ihierarchyitem#copyto)*

*Defined in IHierarchyItem.ts:61*

Creates a copy of this item with a new name in the destination folder.
*__exception__*: LockedException Destination item was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](l_.davstatus#conflict) if destination folder doesn't exist.

*__remarks__*: If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error @paramref multistatus container.

*__remarks__*: A CopyTo method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](l_.iitemcollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string, DavException)} . |

**Returns:** `void`

___
<a id="delete"></a>

###  Delete

▸ **Delete**(multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[Delete](l_.ihierarchyitem#delete)*

*Defined in IHierarchyItem.ts:97*

Deletes this item.
*__exception__*: LockedException This item or its parent was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](l_.davstatus#conflict) if destination folder doesn't exist.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| multistatus | `Error` |  If some items fail to delete but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,DavException)} . |

**Returns:** `void`

___
<a id="getproperties"></a>

###  GetProperties

▸ **GetProperties**(props: *`IList`<[PropertyName](l_.propertyname)>*, allprop: *`boolean`*): `IEnumerable`<[PropertyValue](l_.propertyvalue)>

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[GetProperties](l_.ihierarchyitem#getproperties)*

*Defined in IHierarchyItem.ts:109*

Gets values of all properties or selected properties for this item.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| props | `IList`<[PropertyName](l_.propertyname)> |  with property names which values are requested by WebDAV client. If a property does not exist for this hierarchy item then the property value shall not be returned. |
| allprop | `boolean` |  If it is true it means that besides properties listed in @paramref props you need to return all properties you think may be useful to client. |

**Returns:** `IEnumerable`<[PropertyValue](l_.propertyvalue)>
Enumerable with property values.

___
<a id="getpropertynames"></a>

###  GetPropertyNames

▸ **GetPropertyNames**(): `IEnumerable`<[PropertyName](l_.propertyname)>

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[GetPropertyNames](l_.ihierarchyitem#getpropertynames)*

*Defined in IHierarchyItem.ts:117*

Gets names of all properties for this item.
*__remarks__*: Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.

**Returns:** `IEnumerable`<[PropertyName](l_.propertyname)>
Enumerable with available property names.

___
<a id="moveto"></a>

###  MoveTo

▸ **MoveTo**(destFolder: *[IItemCollection](l_.iitemcollection)*, destName: *`string`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[MoveTo](l_.ihierarchyitem#moveto)*

*Defined in IHierarchyItem.ts:81*

Moves this item to the destination folder under a new name.
*__exception__*: LockedException The source or the destination item was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](l_.davstatus#conflict) if destination folder doesn't exist.

*__remarks__*: If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](l_.iitemcollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,DavException)} . |

**Returns:** `void`

___
<a id="read"></a>

###  Read

▸ **Read**(output: *`ReadableStream`*, startIndex: *`number`*, count: *`number`*): `void`

*Inherited from [IContent](l_.icontent).[Read](l_.icontent#read)*

*Defined in IContent.ts:37*

Reads the file content from the repository and writes it to the specified stream. By default ASP.NET buffers content on server side before sending output. You must turn off buffering to eliminate keeping entire file content in memory before sending: Client application can request only a part of a file specifying @b Range header. Download managers may use this header to download single file using several threads at a time.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| output | `ReadableStream` |  Output stream. |
| startIndex | `number` |  The zero-bazed byte offset in file content at which to begin copying bytes to the output stream. |
| count | `number` |  The number of bytes to be written to the output stream. |

**Returns:** `void`

___
<a id="updateproperties"></a>

###  UpdateProperties

▸ **UpdateProperties**(setProps: *`IList`<[PropertyValue](l_.propertyvalue)>*, delProps: *`IList`<[PropertyName](l_.propertyname)>*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[UpdateProperties](l_.ihierarchyitem#updateproperties)*

*Defined in IHierarchyItem.ts:155*

Adds, modifies and removes properties for this item.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: LockedException This item was locked and client did not provide lock token.

*__exception__*: MultistatusException The exception shall contain statuses for all properties that failed to update. Typical property error statuses:

*   [DavStatus.CONFLICT](l_.davstatus#conflict) \- the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties.
*   [DavStatus.FAILED_DEPENDENCY](l_.davstatus#failed_dependency) \- indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.

*__exception__*: DavException In other cases.

*__remarks__*: In your [IHierarchyItem.UpdateProperties](l_.ihierarchyitem#updateproperties) implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   {@link IAclHierarchyItem.SetOwner(IPrincipal)}
*   {@link IAclHierarchyItem.SetGroup(IPrincipal)}
*   {@link IVersionableItem.SetAutoVersion(AutoVersion)}
*   {@link IDeltaVItem.SetComment(string)}
*   {@link IDeltaVItem.SetCreatorDisplayName(string)}
*   {@link IPrincipal.SetGroupMembers(IList{IPrincipal})}
*   {@link IHierarchyItem.UpdateProperties(IList, IList, MultistatusException)} Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status [DavStatus.FAILED_DEPENDENCY](l_.davstatus#failed_dependency)

*__remarks__*: The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in [DavContextBase.BeforeResponse](l_.davcontextbase#beforeresponse) .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| setProps | `IList`<[PropertyValue](l_.propertyvalue)> |  List of properties to be set. |
| delProps | `IList`<[PropertyName](l_.propertyname)> |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | `Error` |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in [DavContextBase.BeforeResponse](l_.davcontextbase#beforeresponse) , add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,PropertyName,DavException)} . In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `void`

___
<a id="write"></a>

###  Write

▸ **Write**(content: *`WriteStream`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `boolean`

*Inherited from [IContent](l_.icontent).[Write](l_.icontent#write)*

*Defined in IContent.ts:66*

Saves the content of the file from the specified stream to the WebDAV repository.
*__exception__*: LockedException The file was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: DavException In other cases.

*__desc__*: IIS and ASP.NET does not support files upload larger than 2Gb. If you need to upload files larger than 2Gb you must develop HttpListener-based WebDAV server or implement resumable upload interfaces. If you are creating HttpHandler-based WebDAV server you must specify the file maximum upload size in web.config of your web application. By default maximum upload size is set to 4096 KB (4 MB) by ASP.NET. This limit is used to prevent denial of service attacks caused by users posting large files to the server. To increase the upload limit add <httpRuntime> section to your web application web.config file and specify the limit in kilobytes

*__desc__*: When client uploads file to IIS, ASP.NET first creates the file in a the temporary upload directory. Only when the entire file is uploaded to server you can read its content from stream. By default ASP.NET uploads files to @b %FrameworkInstallLocation%\\Temporary ASP.NET Files folder. You must make sure you have enough disk space to keep temporary files uploaded to your server. To change this folder location add the following section to your web.config file

*__desc__*: To avoid temporary file creation and pass content directly to engine set the {@link ResumableUpload.PutUploadProgressAndResumeModule} module in your web.config file. Unlike IIS/ASP.NET, HttpListener-based server does not create any temporary files when handling uploads.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| content | `WriteStream` |  Stream to read the content of the file from. |
| contentType | `string` |  Indicates the media type of the file. |
| startIndex | `number` |  Start offset to which content shall be saved. |
| totalFileSize | `number` |  Entire length of the file. Is is not less then length of @paramref content stream. |

**Returns:** `boolean`
Boolean value indicating whether entire stream was written. This value is used by engine to take decision whether autocheckin shall be performed.

___

