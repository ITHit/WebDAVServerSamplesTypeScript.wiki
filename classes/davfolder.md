[ithit.webdav.server](../wiki) > [DavFolder](davfolder)

# Class: DavFolder

Folder in WebDAV repository.

## Hierarchy

 [DavHierarchyItem](davhierarchyitem)

**↳ DavFolder**

## Implements

* [IHierarchyItem](ihierarchyitem)
* [ILock](class2.ilock)
* [IFolder](class1.ifolder)

## Index

### Properties

* [Path](davfolder#path)
* [context](davfolder#context)
* [fileSystemInfo](davfolder#filesysteminfo)
* [propertyValues](davfolder#propertyvalues)

### Accessors

* [Created](davfolder#created)
* [FullPath](davfolder#fullpath)
* [Modified](davfolder#modified)
* [Name](davfolder#name)

### Methods

* [CopyTo](davfolder#copyto)
* [CreateFile](davfolder#createfile)
* [CreateFolder](davfolder#createfolder)
* [Delete](davfolder#delete)
* [GetActiveLocks](davfolder#getactivelocks)
* [GetChildren](davfolder#getchildren)
* [GetFileAttributes](davfolder#getfileattributes)
* [GetProperties](davfolder#getproperties)
* [GetPropertyNames](davfolder#getpropertynames)
* [GetRelativePath](davfolder#getrelativepath)
* [Lock](davfolder#lock)
* [MoveTo](davfolder#moveto)
* [RefreshLock](davfolder#refreshlock)
* [RequireHasToken](davfolder#requirehastoken)
* [RequireUnlocked](davfolder#requireunlocked)
* [Search](davfolder#search)
* [SetFileAttributes](davfolder#setfileattributes)
* [Unlock](davfolder#unlock)
* [UpdateProperties](davfolder#updateproperties)
* [GetFolder](davfolder#getfolder)

---

## Properties

<a id="path"></a>

###  Path

**● Path**: *`string`*

*Implementation of [IFolder](class1.ifolder).[Path](class1.ifolder#path)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[Path](davhierarchyitem#path)*

*Defined in DavHierarchyItem.ts:48*

Gets path of the item where each part between slashes is encoded.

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

<a id="created"></a>

###  Created

getCreated(): `Date`

*Inherited from [DavHierarchyItem](davhierarchyitem).[Created](davhierarchyitem#created)*

*Defined in DavHierarchyItem.ts:38*

Gets date when the item was created in UTC.

**Returns:** `Date`

___
<a id="fullpath"></a>

###  FullPath

getFullPath(): `string`

*Inherited from [DavHierarchyItem](davhierarchyitem).[FullPath](davhierarchyitem#fullpath)*

*Defined in DavHierarchyItem.ts:51*

Gets full path for this file/folder in the file system.

**Returns:** `string`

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

<a id="copyto"></a>

###  CopyTo

▸ **CopyTo**(destFolder: *[IItemCollection](iitemcollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IFolder](class1.ifolder).[CopyTo](class1.ifolder#copyto)*

*Overrides [DavHierarchyItem](davhierarchyitem).[CopyTo](davhierarchyitem#copyto)*

*Defined in DavFolder.ts:105*

Called when this folder is being copied.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination parent folder. |
| destName | `string` |  New folder name. |
| deep | `boolean` |  Whether children items shall be copied. |
| multistatus | [MultistatusException](multistatusexception) |  Information about child items that failed to copy. |

**Returns:** `void`

___
<a id="createfile"></a>

###  CreateFile

▸ **CreateFile**(name: *`string`*): `any`

*Implementation of [IFolder](class1.ifolder).[CreateFile](class1.ifolder#createfile)*

*Defined in DavFolder.ts:87*

Called when a new file is being created in this folder.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Name of the new file. |

**Returns:** `any`
The new file.

___
<a id="createfolder"></a>

###  CreateFolder

▸ **CreateFolder**(name: *`string`*): `void`

*Implementation of [IFolder](class1.ifolder).[CreateFolder](class1.ifolder#createfolder)*

*Defined in DavFolder.ts:95*

Called when a new folder is being created in this folder.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Name of the new folder. |

**Returns:** `void`

___
<a id="delete"></a>

###  Delete

▸ **Delete**(multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IFolder](class1.ifolder).[Delete](class1.ifolder#delete)*

*Overrides [DavHierarchyItem](davhierarchyitem).[Delete](davhierarchyitem#delete)*

*Defined in DavFolder.ts:122*

Called whan this folder is being deleted.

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
<a id="getchildren"></a>

###  GetChildren

▸ **GetChildren**(propNames: *`IList`<[PropertyName](propertyname)>*): `IEnumerable`<[IHierarchyItem](ihierarchyitem)>

*Implementation of [IFolder](class1.ifolder).[GetChildren](class1.ifolder#getchildren)*

*Defined in DavFolder.ts:64*

Called when children of this folder are being listed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| propNames | `IList`<[PropertyName](propertyname)> |  List of properties to retrieve with the children. They will be queried by the engine later. |

**Returns:** `IEnumerable`<[IHierarchyItem](ihierarchyitem)>
Children of this folder.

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

*Implementation of [IFolder](class1.ifolder).[GetProperties](class1.ifolder#getproperties)*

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

*Implementation of [IFolder](class1.ifolder).[GetPropertyNames](class1.ifolder#getpropertynames)*

*Inherited from [DavHierarchyItem](davhierarchyitem).[GetPropertyNames](davhierarchyitem#getpropertynames)*

*Defined in DavHierarchyItem.ts:128*

Retrieves names of all user defined properties.

**Returns:** `IEnumerable`<[PropertyName](propertyname)>
Property names.

___
<a id="getrelativepath"></a>

###  GetRelativePath

▸ **GetRelativePath**(filePath: *`string`*): `string`

*Defined in DavFolder.ts:144*

Converts path on disk to encoded relative path.
*__remarks__*: The Search.CollatorDSO provider returns "documents" as "my documents". There is no any real solution for this, so to build path we just replace "my documents" manually.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| filePath | `string` |  Path returned by Windows Search. |

**Returns:** `string`
Returns relative encoded path for an item.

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

*Implementation of [IFolder](class1.ifolder).[MoveTo](class1.ifolder#moveto)*

*Overrides [DavHierarchyItem](davhierarchyitem).[MoveTo](davhierarchyitem#moveto)*

*Defined in DavFolder.ts:115*

Called when this folder is being moved or renamed.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  New name of this folder. |
| multistatus | [MultistatusException](multistatusexception) |  Information about child items that failed to move. |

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
<a id="search"></a>

###  Search

▸ **Search**(searchString: *`string`*, options: *`any`*, propNames: *`List`<[PropertyName](propertyname)>*): `void`

*Defined in DavFolder.ts:134*

Searches files and folders in current folder using search phrase and options.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| searchString | `string` |  A phrase to search. |
| options | `any` |  Search options. |
| propNames | `List`<[PropertyName](propertyname)> |  List of properties to retrieve with each item returned by this method. They will be requested by the Engine in @see IHierarchyItemAsync.GetPropertiesAsync(IList{PropertyName}, bool) call. |

**Returns:** `void`
List of @see IHierarchyItemAsync  satisfying search request.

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

*Implementation of [IFolder](class1.ifolder).[UpdateProperties](class1.ifolder#updateproperties)*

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
<a id="getfolder"></a>

### `<Static>` GetFolder

▸ **GetFolder**(context: *[DavContext](davcontext)*, path: *`string`*):  [DavFolder](davfolder) &#124; `null`

*Defined in DavFolder.ts:30*

Returns folder that corresponds to path.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContext](davcontext) |  WebDAV Context. |
| path | `string` |  Encoded path relative to WebDAV root folder. |

**Returns:**  [DavFolder](davfolder) &#124; `null`

Folder instance or null if physical folder not found in file system.

___

