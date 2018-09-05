[ithit.webdav.server](../wiki) > [DavFile](davfile)

# Class: DavFile

Represents file in WebDAV repository.

## Hierarchy

 [DavHierarchyItem](davhierarchyitem)

**↳ DavFile**

## Implements

* [IHierarchyItem](ihierarchyitem)
* [ILock](class2.ilock)
* [IFile](class1.ifile)

## Index

### Properties

* [Path](davfile#path)
* [Snippet](davfile#snippet)
* [TotalContentLength](davfile#totalcontentlength)
* [context](davfile#context)
* [fileSystemInfo](davfile#filesysteminfo)
* [propertyValues](davfile#propertyvalues)

### Accessors

* [BytesUploaded](davfile#bytesuploaded)
* [ContentLength](davfile#contentlength)
* [ContentType](davfile#contenttype)
* [Created](davfile#created)
* [Etag](davfile#etag)
* [FullPath](davfile#fullpath)
* [LastChunkSaved](davfile#lastchunksaved)
* [Modified](davfile#modified)
* [Name](davfile#name)

### Methods

* [CancelUploadAsync](davfile#canceluploadasync)
* [ContainsDownloadParam](davfile#containsdownloadparam)
* [CopyTo](davfile#copyto)
* [Delete](davfile#delete)
* [GetActiveLocks](davfile#getactivelocks)
* [GetFileAttributes](davfile#getfileattributes)
* [GetProperties](davfile#getproperties)
* [GetPropertyNames](davfile#getpropertynames)
* [GetUploadProgress](davfile#getuploadprogress)
* [Lock](davfile#lock)
* [MoveTo](davfile#moveto)
* [Read](davfile#read)
* [RefreshLock](davfile#refreshlock)
* [RequireHasToken](davfile#requirehastoken)
* [RequireUnlocked](davfile#requireunlocked)
* [SetFileAttributes](davfile#setfileattributes)
* [Unlock](davfile#unlock)
* [UpdateProperties](davfile#updateproperties)
* [Write](davfile#write)
* [GetFile](davfile#getfile)

---

## Properties

<a id="path"></a>

###  Path

**● Path**: *`string`*

*Implementation of [IFile](class1.ifile).[Path](class1.ifile#path)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[Path](davhierarchyitem#path)*

*Defined in DavHierarchyItem.ts:48*

Gets path of the item where each part between slashes is encoded.

___
<a id="snippet"></a>

###  Snippet

**● Snippet**: *`string`*

*Defined in DavFile.ts:40*

Gets or Sets snippet of file content that matches search conditions.

___
<a id="totalcontentlength"></a>

###  TotalContentLength

**● TotalContentLength**: *`number`*

*Defined in DavFile.ts:148*

Gets total length of the file being uploaded.

___
<a id="context"></a>

###  context

**● context**: *[DavContext](davcontext)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[context](davhierarchyitem#context)*

*Defined in DavHierarchyItem.ts:57*

WebDAV Context.

___
<a id="filesysteminfo"></a>

###  fileSystemInfo

**● fileSystemInfo**: *`Stats`*

*Inherited from [DavHierarchyItem](davhierarchyitem).[fileSystemInfo](davhierarchyitem#filesysteminfo)*

*Defined in DavHierarchyItem.ts:27*

Corresponding file or folder in the file system.

___
<a id="propertyvalues"></a>

###  propertyValues

**● propertyValues**: *[PropertyValue](propertyvalue)[]*

*Inherited from [DavHierarchyItem](davhierarchyitem).[propertyValues](davhierarchyitem#propertyvalues)*

*Defined in DavHierarchyItem.ts:60*

User defined property values.

___

## Accessors

<a id="bytesuploaded"></a>

###  BytesUploaded

getBytesUploaded(): `number`

*Defined in DavFile.ts:143*

Gets number of bytes uploaded sofar.

**Returns:** `number`

___
<a id="contentlength"></a>

###  ContentLength

getContentLength(): `number`

*Defined in DavFile.ts:28*

Gets length of the file.

**Returns:** `number`

___
<a id="contenttype"></a>

###  ContentType

getContentType(): `string`

*Defined in DavFile.ts:23*

Gets content type.

**Returns:** `string`

___
<a id="created"></a>

###  Created

getCreated(): `Date`

*Inherited from [DavHierarchyItem](davhierarchyitem).[Created](davhierarchyitem#created)*

*Defined in DavHierarchyItem.ts:38*

Gets date when the item was created in UTC.

**Returns:** `Date`

___
<a id="etag"></a>

###  Etag

getEtag(): `string`

*Defined in DavFile.ts:36*

Gets entity tag - string that identifies current state of resource's content.
*__remarks__*: This property shall return different value if content changes.

**Returns:** `string`

___
<a id="fullpath"></a>

###  FullPath

getFullPath(): `string`

*Inherited from [DavHierarchyItem](davhierarchyitem).[FullPath](davhierarchyitem#fullpath)*

*Defined in DavHierarchyItem.ts:51*

Gets full path for this file/folder in the file system.

**Returns:** `string`

___
<a id="lastchunksaved"></a>

###  LastChunkSaved

getLastChunkSaved(): `Date`

*Defined in DavFile.ts:138*

Gets date when last chunk was saved to this file.

**Returns:** `Date`

___
<a id="modified"></a>

###  Modified

getModified(): `Date`

*Inherited from [DavHierarchyItem](davhierarchyitem).[Modified](davhierarchyitem#modified)*

*Defined in DavHierarchyItem.ts:43*

Gets date when the item was last modified in UTC.

**Returns:** `Date`

___
<a id="name"></a>

###  Name

getName(): `string`

*Inherited from [DavHierarchyItem](davhierarchyitem).[Name](davhierarchyitem#name)*

*Defined in DavHierarchyItem.ts:33*

Gets name of the item.

**Returns:** `string`

___

## Methods

<a id="canceluploadasync"></a>

###  CancelUploadAsync

▸ **CancelUploadAsync**(): `void`

*Defined in DavFile.ts:134*

Called when client cancels upload in Ajax client.
*__remarks__*: Client do not plan to restore upload. Remove any temporary files / cleanup resources here.

**Returns:** `void`

___
<a id="containsdownloadparam"></a>

###  ContainsDownloadParam

▸ **ContainsDownloadParam**(url: *`string`*): `boolean`

*Defined in DavFile.ts:158*

**Parameters:**

| Param | Type |
| ------ | ------ |
| url | `string` |

**Returns:** `boolean`

___
<a id="copyto"></a>

###  CopyTo

▸ **CopyTo**(destFolder: *[IItemCollection](iitemcollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IFile](class1.ifile).[CopyTo](class1.ifile#copyto)*

*Overrides [DavHierarchyItem](davhierarchyitem).[CopyTo](davhierarchyitem#copyto)*

*Defined in DavFile.ts:108*

Called when this file is being copied.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  New file name. |
| deep | `boolean` |  Whether children items shall be copied. Ignored for files. |
| multistatus | [MultistatusException](multistatusexception) |  Information about items that failed to copy. |

**Returns:** `void`

___
<a id="delete"></a>

###  Delete

▸ **Delete**(multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IFile](class1.ifile).[Delete](class1.ifile#delete)*

*Overrides [DavHierarchyItem](davhierarchyitem).[Delete](davhierarchyitem#delete)*

*Defined in DavFile.ts:125*

Called whan this file is being deleted.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| multistatus | [MultistatusException](multistatusexception) |  Information about items that failed to delete. |

**Returns:** `void`

___
<a id="getactivelocks"></a>

###  GetActiveLocks

▸ **GetActiveLocks**(): `IEnumerable`<[LockInfo](class2.lockinfo)>

*Implementation of [ILock](class2.ilock).[GetActiveLocks](class2.ilock#getactivelocks)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[GetActiveLocks](davhierarchyitem#getactivelocks)*

*Defined in DavHierarchyItem.ts:178*

Retrieves non expired locks for this item.

**Returns:** `IEnumerable`<[LockInfo](class2.lockinfo)>
Enumerable with information about locks.

___
<a id="getfileattributes"></a>

###  GetFileAttributes

▸ **GetFileAttributes**(value: *`any`*): `void`

*Inherited from [DavHierarchyItem](davhierarchyitem).[GetFileAttributes](davhierarchyitem#getfileattributes)*

*Defined in DavHierarchyItem.ts:166*

Returns Windows file attributes (readonly, hidden etc.) for this file/folder.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `any` |

**Returns:** `void`
Windows file attributes.

___
<a id="getproperties"></a>

###  GetProperties

▸ **GetProperties**(props: *`IList`<[PropertyName](propertyname)>*, allprop: *`boolean`*): `IEnumerable`<[PropertyValue](propertyvalue)>

*Implementation of [IFile](class1.ifile).[GetProperties](class1.ifile#getproperties)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[GetProperties](davhierarchyitem#getproperties)*

*Defined in DavHierarchyItem.ts:108*

Retrieves user defined property values.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| props | `IList`<[PropertyName](propertyname)> |
| allprop | `boolean` |  Whether all properties shall be retrieved. |

**Returns:** `IEnumerable`<[PropertyValue](propertyvalue)>
Property values.

___
<a id="getpropertynames"></a>

###  GetPropertyNames

▸ **GetPropertyNames**(): `IEnumerable`<[PropertyName](propertyname)>

*Implementation of [IFile](class1.ifile).[GetPropertyNames](class1.ifile#getpropertynames)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[GetPropertyNames](davhierarchyitem#getpropertynames)*

*Defined in DavHierarchyItem.ts:128*

Retrieves names of all user defined properties.

**Returns:** `IEnumerable`<[PropertyName](propertyname)>
Property names.

___
<a id="getuploadprogress"></a>

###  GetUploadProgress

▸ **GetUploadProgress**(): `void`

*Defined in DavFile.ts:154*

Returns instance of @see IUploadProgressAsync interface.

**Returns:** `void`
Just returns this class.

___
<a id="lock"></a>

###  Lock

▸ **Lock**(level: *[LockLevel](class2.locklevel)*, isDeep: *`boolean`*, requestedTimeOut: *`Date`*, owner: *`string`*): `void`

*Implementation of [ILock](class2.ilock).[Lock](class2.ilock#lock)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[Lock](davhierarchyitem#lock)*

*Defined in DavHierarchyItem.ts:208*

Locks this item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](class2.locklevel) |  Whether lock is share or exclusive. |
| isDeep | `boolean` |  Whether lock is deep. |
| requestedTimeOut | `Date` |  Lock timeout which was requested by client. Server may ignore this parameter and set any timeout. |
| owner | `string` |  Owner of the lock as specified by client. |

**Returns:** `void`

Instance of @see LockResult  with information about the lock.

___
<a id="moveto"></a>

###  MoveTo

▸ **MoveTo**(destFolder: *[IItemCollection](iitemcollection)*, destName: *`string`*, multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IFile](class1.ifile).[MoveTo](class1.ifile#moveto)*

*Overrides [DavHierarchyItem](davhierarchyitem).[MoveTo](davhierarchyitem#moveto)*

*Defined in DavFile.ts:118*

Called when this file is being moved or renamed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  New name of this file. |
| multistatus | [MultistatusException](multistatusexception) |  Information about items that failed to move. |

**Returns:** `void`

___
<a id="read"></a>

###  Read

▸ **Read**(output: *`ReadableStream`*, startIndex: *`number`*, count: *`number`*): `void`

*Implementation of [IFile](class1.ifile).[Read](class1.ifile#read)*

*Defined in DavFile.ts:82*

Called when a client is downloading a file. Copies file contents to ouput stream.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| output | `ReadableStream` |  Stream to copy contents to. |
| startIndex | `number` |  The zero-bazed byte offset in file content at which to begin copying bytes to the output stream. |
| count | `number` |  The number of bytes to be written to the output stream. |

**Returns:** `void`

___
<a id="refreshlock"></a>

###  RefreshLock

▸ **RefreshLock**(token: *`string`*, requestedTimeOut: *`Date`*): `void`

*Implementation of [ILock](class2.ilock).[RefreshLock](class2.ilock#refreshlock)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[RefreshLock](davhierarchyitem#refreshlock)*

*Defined in DavHierarchyItem.ts:219*

Updates lock timeout information on this item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| token | `string` |  Lock token. |
| requestedTimeOut | `Date` |  Lock timeout which was requested by client. Server may ignore this parameter and set any timeout. |

**Returns:** `void`

Instance of @see LockResult  with information about the lock.

___
<a id="requirehastoken"></a>

###  RequireHasToken

▸ **RequireHasToken**(skipShared?: *`boolean`*): `void`

*Inherited from [DavHierarchyItem](davhierarchyitem).[RequireHasToken](davhierarchyitem#requirehastoken)*

*Defined in DavHierarchyItem.ts:229*

Check that if the item is locked then client has submitted correct lock token.

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Default value` skipShared | `boolean` | false |

**Returns:** `void`

___
<a id="requireunlocked"></a>

###  RequireUnlocked

▸ **RequireUnlocked**(skipShared: *`boolean`*): `void`

*Inherited from [DavHierarchyItem](davhierarchyitem).[RequireUnlocked](davhierarchyitem#requireunlocked)*

*Defined in DavHierarchyItem.ts:235*

Ensure that there are no active locks on the item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| skipShared | `boolean` |  Whether shared locks shall be checked. |

**Returns:** `void`

___
<a id="setfileattributes"></a>

###  SetFileAttributes

▸ **SetFileAttributes**(value: *`any`*): `void`

*Inherited from [DavHierarchyItem](davhierarchyitem).[SetFileAttributes](davhierarchyitem#setfileattributes)*

*Defined in DavHierarchyItem.ts:172*

Sets Windows file attributes (readonly, hidden etc.) on this item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| value | `any` |  File attributes. |

**Returns:** `void`

___
<a id="unlock"></a>

###  Unlock

▸ **Unlock**(lockToken: *`string`*): `void`

*Implementation of [ILock](class2.ilock).[Unlock](class2.ilock#unlock)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[Unlock](davhierarchyitem#unlock)*

*Defined in DavHierarchyItem.ts:226*

Removes lock with the specified token from this item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| lockToken | `string` |  Lock with this token should be removed from the item. |

**Returns:** `void`

___
<a id="updateproperties"></a>

###  UpdateProperties

▸ **UpdateProperties**(setProps: *`IList`<[PropertyValue](propertyvalue)>*, delProps: *`IList`<[PropertyName](propertyname)>*, multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IFile](class1.ifile).[UpdateProperties](class1.ifile#updateproperties)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[UpdateProperties](davhierarchyitem#updateproperties)*

*Defined in DavHierarchyItem.ts:160*

Saves property values to extended attribute.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| setProps | `IList`<[PropertyValue](propertyvalue)> |  Properties to be set. |
| delProps | `IList`<[PropertyName](propertyname)> |  Properties to be deleted. |
| multistatus | [MultistatusException](multistatusexception) |  Information about properties that failed to create, update or delate. |

**Returns:** `void`

___
<a id="write"></a>

###  Write

▸ **Write**(content: *`WriteStream`*, contentType: *`string`*, startIndex: *`number`*, totalFileSize: *`number`*): `boolean`

*Implementation of [IFile](class1.ifile).[Write](class1.ifile#write)*

*Defined in DavFile.ts:96*

Called when a file or its part is being uploaded.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| content | `WriteStream` |  Stream to read the content of the file from. |
| contentType | `string` |  Indicates the media type of the file. |
| startIndex | `number` |  Starting byte in target file for which data comes in @paramref content stream. |
| totalFileSize | `number` |  Size of file as it will be after all parts are uploaded. -1 if unknown (in case of chunked upload). |

**Returns:** `boolean`
Whether the whole stream has been written. This result is used by the engine to determine
if auto checkin shall be performed (if auto versioning is used).

___
<a id="getfile"></a>

### `<Static>` GetFile

▸ **GetFile**(context: *[DavContext](davcontext)*, path: *`string`*):  [DavFile](davfile) &#124; `null`

*Defined in DavFile.ts:48*

Returns file that corresponds to path.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContext](davcontext) |  WebDAV Context. |
| path | `string` |  Encoded path relative to WebDAV root folder. |

**Returns:**  [DavFile](davfile) &#124; `null`

File instance or null if physical file is not found in file system.

___

