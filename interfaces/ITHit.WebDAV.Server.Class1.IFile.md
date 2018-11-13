[ithit.webdav.server](Home) > [Class1](ITHit.WebDAV.Server.Class1) > [IFile](ITHit.WebDAV.Server.Class1.IFile)

# Interface: IFile


Represents a file in the WebDAV repository.



 *__remarks__*: 

This interface represents a file in a repository. This is a marker interface derived from [IContent](ITHit.WebDAV.Server.IContent) and [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) , it does not add any additional properties or methods. [IContent.contentType](ITHit.WebDAV.Server.IContent#contenttype) property must return the MIME type of the file.
 


## Hierarchy

 [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)

 [IContent](ITHit.WebDAV.Server.IContent)

**↳ IFile**

## Index

### Properties

* [contentLength](ITHit.WebDAV.Server.Class1.IFile#contentlength)
* [contentType](ITHit.WebDAV.Server.Class1.IFile#contenttype)
* [created](ITHit.WebDAV.Server.Class1.IFile#created)
* [etag](ITHit.WebDAV.Server.Class1.IFile#etag)
* [modified](ITHit.WebDAV.Server.Class1.IFile#modified)
* [name](ITHit.WebDAV.Server.Class1.IFile#name)
* [path](ITHit.WebDAV.Server.Class1.IFile#path)

### Methods

* [copyTo](ITHit.WebDAV.Server.Class1.IFile#copyto)
* [delete](ITHit.WebDAV.Server.Class1.IFile#delete)
* [getProperties](ITHit.WebDAV.Server.Class1.IFile#getproperties)
* [getPropertyNames](ITHit.WebDAV.Server.Class1.IFile#getpropertynames)
* [moveTo](ITHit.WebDAV.Server.Class1.IFile#moveto)
* [read](ITHit.WebDAV.Server.Class1.IFile#read)
* [updateProperties](ITHit.WebDAV.Server.Class1.IFile#updateproperties)
* [write](ITHit.WebDAV.Server.Class1.IFile#write)

---

## Properties

<a id="contentlength"></a>

###  contentLength

**● contentLength**: *`number`*

*Inherited from [IContent](ITHit.WebDAV.Server.IContent).[contentLength](ITHit.WebDAV.Server.IContent#contentlength)*

*Defined in IContent.ts:23*


Gets the size of the file content in bytes.


___
<a id="contenttype"></a>

###  contentType

**● contentType**: *`string`*

*Inherited from [IContent](ITHit.WebDAV.Server.IContent).[contentType](ITHit.WebDAV.Server.IContent#contenttype)*

*Defined in IContent.ts:19*


Gets the media type of the file. The mime-type provided by this property is returned in a Content-Type header with GET request. When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.


___
<a id="created"></a>

###  created

**● created**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[created](ITHit.WebDAV.Server.IHierarchyItem#created)*

*Defined in IHierarchyItem.ts:32*


Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).


___
<a id="etag"></a>

###  etag

**● etag**: *`string`*

*Inherited from [IContent](ITHit.WebDAV.Server.IContent).[etag](ITHit.WebDAV.Server.IContent#etag)*

*Defined in IContent.ts:30*


Gets entity tag - string that identifies current state of resource's content. More information about etags is available here: [http://en.wikipedia.org/wiki/HTTP\_ETag](http://en.wikipedia.org/wiki/HTTP_ETag) You can return here either cheksum or hash or counter which increases with every modification. This property shall return different value if content changes.


___
<a id="modified"></a>

###  modified

**● modified**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[modified](ITHit.WebDAV.Server.IHierarchyItem#modified)*

*Defined in IHierarchyItem.ts:39*


Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).



 *__remarks__*: 

Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.
 



___
<a id="name"></a>

###  name

**● name**: *`string`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[name](ITHit.WebDAV.Server.IHierarchyItem#name)*

*Defined in IHierarchyItem.ts:27*


Gets the name of the item in repository.


___
<a id="path"></a>

###  path

**● path**: *`string`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[path](ITHit.WebDAV.Server.IHierarchyItem#path)*

*Defined in IHierarchyItem.ts:51*


Unique item path in the repository relative to storage root.



 *__remarks__*: 

The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath) property and attach it to url returned by [path](ITHit.WebDAV.Server.Class1.IFile#path) property.

Every part of the path (between '/' characters) shall be encoded,
 



___

## Methods

<a id="copyto"></a>

###  copyTo

▸ **copyTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[copyTo](ITHit.WebDAV.Server.IHierarchyItem#copyto)*

*Defined in IHierarchyItem.ts:77*


Creates a copy of this item with a new name in the destination folder.


 
 *__exception__*: LockedException Destination item was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.
 


 
 *__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) if destination folder doesn't exist.
 



 *__remarks__*: 

If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error <paramref name="multistatus" />  container.

A CopyTo method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](ITHit.WebDAV.Server.IItemCollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into <paramref name="multistatus" /> using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `void`

___
<a id="delete"></a>

###  delete

▸ **delete**(multistatus: *`Error`*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[delete](ITHit.WebDAV.Server.IHierarchyItem#delete)*

*Defined in IHierarchyItem.ts:113*


Deletes this item.


 
 *__exception__*: LockedException This item or its parent was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.
 


 
 *__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) if destination folder doesn't exist.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| multistatus | `Error` |  If some items fail to delete but operation in whole shall be continued, add information about the error into @paramref multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `Promise`<`void`>

___
<a id="getproperties"></a>

###  getProperties

▸ **getProperties**(props: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*, allprop: *`boolean`*): `Promise`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getProperties](ITHit.WebDAV.Server.IHierarchyItem#getproperties)*

*Defined in IHierarchyItem.ts:124*


Gets values of all properties or selected properties for this item. If a property does not exist for this hierarchy item then the property value shall not be returned.


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: DavException In other cases.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| props | [PropertyName](ITHit.WebDAV.Server.PropertyName)[] |
| allprop | `boolean` |  If it is true it means that besides properties listed in @paramref props you need to return all properties you think may be useful to client. |

**Returns:** `Promise`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]>
Enumerable with property values.

___
<a id="getpropertynames"></a>

###  getPropertyNames

▸ **getPropertyNames**(): `Promise`<[PropertyName](ITHit.WebDAV.Server.PropertyName)[]>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getPropertyNames](ITHit.WebDAV.Server.IHierarchyItem#getpropertynames)*

*Defined in IHierarchyItem.ts:132*


Gets names of all properties for this item.



 *__remarks__*: 

Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.
 



**Returns:** `Promise`<[PropertyName](ITHit.WebDAV.Server.PropertyName)[]>
Enumerable with available property names.

___
<a id="moveto"></a>

###  moveTo

▸ **moveTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[moveTo](ITHit.WebDAV.Server.IHierarchyItem#moveto)*

*Defined in IHierarchyItem.ts:97*


Moves this item to the destination folder under a new name.


 
 *__exception__*: LockedException The source or the destination item was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.
 


 
 *__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) if destination folder doesn't exist.
 



 *__remarks__*: 

If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](ITHit.WebDAV.Server.IItemCollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `void`

___
<a id="read"></a>

###  read

▸ **read**(output: *`ServerResponse`*, startIndex: *`number`*, count: *`number`*): `Promise`<`void`>

*Inherited from [IContent](ITHit.WebDAV.Server.IContent).[read](ITHit.WebDAV.Server.IContent#read)*

*Defined in IContent.ts:44*


Reads the file content from the repository and writes it to the specified stream. By default ASP.NET buffers content on server side before sending output. You must turn off buffering to eliminate keeping entire file content in memory before sending: Client application can request only a part of a file specifying @b Range header. Download managers may use this header to download single file using several threads at a time.


 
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
<a id="updateproperties"></a>

###  updateProperties

▸ **updateProperties**(setProps: *[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]*, delProps: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties)*

*Defined in IHierarchyItem.ts:173*


Adds, modifies and removes properties for this item.


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: LockedException This item was locked and client did not provide lock token.
 


 
 *__exception__*: MultistatusException The exception shall contain statuses for all properties that failed to update. Typical property error statuses:

*   [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) - the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties.
*   [DavStatus.FAILED\_DEPENDENCY](ITHit.WebDAV.Server.DavStatus#failed_dependency) - indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.
 


 
 *__exception__*: DavException In other cases.
 



 *__remarks__*: 

In your [IHierarchyItem.updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties) implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   {@link IAclHierarchyItem.setOwner}
*   {@link IAclHierarchyItem.setGroup}
*   [IVersionableItem.setAutoVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#setautoversion)
*   [IDeltaVItem.setComment](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#setcomment)
*   [IDeltaVItem.setCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#setcreatordisplayname)
*   {@link IPrincipal.setGroupMembers}
*   [IHierarchyItem.updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties) Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status [DavStatus.FAILED\_DEPENDENCY](ITHit.WebDAV.Server.DavStatus#failed_dependency)

The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) .
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| setProps | [PropertyValue](ITHit.WebDAV.Server.PropertyValue)[] |  List of properties to be set. |
| delProps | [PropertyName](ITHit.WebDAV.Server.PropertyName)[] |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | `Error` |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) , add information about the error into @paramref multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `void`

___
<a id="write"></a>

###  write

▸ **write**(content: *`IncomingMessage`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `Promise`<`boolean`>

*Inherited from [IContent](ITHit.WebDAV.Server.IContent).[write](ITHit.WebDAV.Server.IContent#write)*

*Defined in IContent.ts:75*


Saves the content of the file from the specified stream to the WebDAV repository.


 
 *__exception__*: LockedException The file was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: DavException In other cases.
 


 
 *__desc__*: IIS and ASP.NET does not support files upload larger than 2Gb. If you need to upload files larger than 2Gb you must develop HttpListener-based WebDAV server or implement resumable upload interfaces. If you are creating HttpHandler-based WebDAV server you must specify the file maximum upload size in web.config of your web application. By default maximum upload size is set to 4096 KB (4 MB) by ASP.NET. This limit is used to prevent denial of service attacks caused by users posting large files to the server. To increase the upload limit add <httpRuntime> section to your web application web.config file and specify the limit in kilobytes
 


 
 *__desc__*: When client uploads file to IIS, ASP.NET first creates the file in a the temporary upload directory. Only when the entire file is uploaded to server you can read its content from stream. By default ASP.NET uploads files to @b %FrameworkInstallLocation%\\Temporary ASP.NET Files folder. You must make sure you have enough disk space to keep temporary files uploaded to your server. To change this folder location add the following section to your web.config file
 


 
 *__desc__*: To avoid temporary file creation and pass content directly to engine set the {@link ResumableUpload.putUploadProgressAndResumeModule} module in your web.config file. Unlike IIS/ASP.NET, HttpListener-based server does not create any temporary files when handling uploads.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| content | `IncomingMessage` |  Stream to read the content of the file from. |
| contentType | `string` |  Indicates the media type of the file. |
| startIndex | `number` |  Start offset to which content shall be saved. |
| totalFileSize | `number` |  Entire length of the file. Is is not less then length of <paramref name="multistatus" /> stream. |

**Returns:** `Promise`<`boolean`>
Boolean value indicating whether entire stream was written. This value is used by engine to take decision whether
autocheckin shall be performed.

___

