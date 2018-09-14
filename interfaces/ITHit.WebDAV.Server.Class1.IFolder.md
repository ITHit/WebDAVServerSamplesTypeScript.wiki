[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Class1](ITHit.WebDAV.Server.Class1) > [IFolder](ITHit.WebDAV.Server.Class1.IFolder)

# Interface: IFolder

Represents a folder in the WebDAV repository.

#####
*__remarks__*:   
Defines properties and methods that WebDAV server folder items must implement. In addition to methods and properties provided by [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) and [IItemCollection](ITHit.WebDAV.Server.IItemCollection) interfaces, this interface also provides methods for creating folders and files.

## Hierarchy

↳  [IItemCollection](ITHit.WebDAV.Server.IItemCollection)

 [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)

**↳ IFolder**

## Index

### Properties

* [created](ITHit.WebDAV.Server.Class1.IFolder#created)
* [modified](ITHit.WebDAV.Server.Class1.IFolder#modified)
* [name](ITHit.WebDAV.Server.Class1.IFolder#name)
* [path](ITHit.WebDAV.Server.Class1.IFolder#path)

### Methods

* [copyTo](ITHit.WebDAV.Server.Class1.IFolder#copyto)
* [createFile](ITHit.WebDAV.Server.Class1.IFolder#createfile)
* [createFolder](ITHit.WebDAV.Server.Class1.IFolder#createfolder)
* [delete](ITHit.WebDAV.Server.Class1.IFolder#delete)
* [getChildren](ITHit.WebDAV.Server.Class1.IFolder#getchildren)
* [getProperties](ITHit.WebDAV.Server.Class1.IFolder#getproperties)
* [getPropertyNames](ITHit.WebDAV.Server.Class1.IFolder#getpropertynames)
* [moveTo](ITHit.WebDAV.Server.Class1.IFolder#moveto)
* [updateProperties](ITHit.WebDAV.Server.Class1.IFolder#updateproperties)

---

## Properties

<a id="created"></a>

###  created

**● created**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[created](ITHit.WebDAV.Server.IHierarchyItem#created)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[created](ITHit.WebDAV.Server.IHierarchyItem#created)*

*Defined in IHierarchyItem.d.ts:34*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

#####

___
<a id="modified"></a>

###  modified

**● modified**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[modified](ITHit.WebDAV.Server.IHierarchyItem#modified)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[modified](ITHit.WebDAV.Server.IHierarchyItem#modified)*

*Defined in IHierarchyItem.d.ts:41*

Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).

#####
*__remarks__*:   
Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.

___
<a id="name"></a>

###  name

**● name**: *`string`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[name](ITHit.WebDAV.Server.IHierarchyItem#name)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[name](ITHit.WebDAV.Server.IHierarchyItem#name)*

*Defined in IHierarchyItem.d.ts:29*

Gets the name of the item in repository.

#####

___
<a id="path"></a>

###  path

**● path**: *`string`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[path](ITHit.WebDAV.Server.IHierarchyItem#path)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[path](ITHit.WebDAV.Server.IHierarchyItem#path)*

*Defined in IHierarchyItem.d.ts:58*

Unique item path in the repository relative to storage root.

#####
*__remarks__*:   

The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath) property and attach it to url returned by [path](ITHit.WebDAV.Server.IHierarchyItem#path) property.

Every part of the path (between '/' characters) shall be encoded, for example using [EncodeUtil](ITHit.WebDAV.Server.EncodeUtil) .

Examples:

*   File: myfolder/my%20doc.docx
  
*   Folder: myfolder/folder/
  
*   History item: myfolder/mydoc.docx?history
  
*   Version: myfolder/mydoc.docx?version=5

___

## Methods

<a id="copyto"></a>

###  copyTo

▸ **copyTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[copyTo](ITHit.WebDAV.Server.IHierarchyItem#copyto)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[copyTo](ITHit.WebDAV.Server.IHierarchyItem#copyto)*

*Defined in IHierarchyItem.d.ts:83*

Creates a copy of this item with a new name in the destination folder.

#####
*__remarks__*:   

If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error container.

A CopyTo method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) Destination item was locked and client did not provide lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases. Possible status value is if destination folder doesn't exist.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](ITHit.WebDAV.Server.IItemCollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  If some items fail to copy but operation in whole shall be continued, add information about the error into <paramref name="multistatus" /> using [addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `Promise`<`void`>
.

___
<a id="createfile"></a>

###  createFile

▸ **createFile**(name: *`string`*): `Promise`<[IFile](ITHit.WebDAV.Server.Class1.IFile)>

*Defined in Class1/IFolder.d.ts:34*

Creates new WebDAV file with the specified name in this folder.

#####
*__remarks__*:   
You must create a file in your repository during this call. After calling this method Engine calls [IContent.write](ITHit.WebDAV.Server.IContent#write) .

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This folder was locked. Client did not provide the lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Name of the file to create. |

**Returns:** `Promise`<[IFile](ITHit.WebDAV.Server.Class1.IFile)>
New file instance created in this call.

___
<a id="createfolder"></a>

###  createFolder

▸ **createFolder**(name: *`string`*): `Promise`<`void`>

*Defined in Class1/IFolder.d.ts:46*

Creates new WebDAV folder with the specified name in this folder.

#####
*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This folder was locked. Client did not provide the lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Name of the folder to create. |

**Returns:** `Promise`<`void`>
.

___
<a id="delete"></a>

###  delete

▸ **delete**(multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[delete](ITHit.WebDAV.Server.IHierarchyItem#delete)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[delete](ITHit.WebDAV.Server.IHierarchyItem#delete)*

*Defined in IHierarchyItem.d.ts:115*

Deletes this item.

#####
*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This item or its parent was locked and client did not provide lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases. Possible status value is if destination folder doesn't exist.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  If some items fail to delete but operation in whole shall be continued, add information about the error into <paramref name="multistatus" /> using [addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `Promise`<`void`>
.

___
<a id="getchildren"></a>

###  getChildren

▸ **getChildren**(propNames: *`IList`<[PropertyName](ITHit.WebDAV.Server.PropertyName)>*): `Promise`<`IEnumerable`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)>>

*Inherited from [IItemCollection](ITHit.WebDAV.Server.IItemCollection).[getChildren](ITHit.WebDAV.Server.IItemCollection#getchildren)*

*Defined in IItemCollection.d.ts:25*

Gets direct children of this folder.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| propNames | `IList`<[PropertyName](ITHit.WebDAV.Server.PropertyName)> |  List of properties requested by the client. |

**Returns:** `Promise`<`IEnumerable`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)>>
(System.Collections.Generic.IEnumerable`1)  with [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)  items. Each item is a file or folder item.

___
<a id="getproperties"></a>

###  getProperties

▸ **getProperties**(props: *`IList`<[PropertyName](ITHit.WebDAV.Server.PropertyName)>*, allprop: *`boolean`*): `Promise`<`IEnumerable`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)>>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getProperties](ITHit.WebDAV.Server.IHierarchyItem#getproperties)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getProperties](ITHit.WebDAV.Server.IHierarchyItem#getproperties)*

*Defined in IHierarchyItem.d.ts:126*

Gets values of all properties or selected properties for this item.

#####
*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| props | `IList`<[PropertyName](ITHit.WebDAV.Server.PropertyName)> |  (System.Collections.Generic.IEnumerable`1) with property names which values are requested by WebDAV client. If a property does not exist for this hierarchy item then the property value shall not be returned. |
| allprop | `boolean` |  If it is <c>true</c> it means that besides properties listed in <paramref name="props" /> you need to return all properties you think may be useful to client. |

**Returns:** `Promise`<`IEnumerable`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)>>
Enumerable with property values.

___
<a id="getpropertynames"></a>

###  getPropertyNames

▸ **getPropertyNames**(): `Promise`<`IEnumerable`<[PropertyName](ITHit.WebDAV.Server.PropertyName)>>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getPropertyNames](ITHit.WebDAV.Server.IHierarchyItem#getpropertynames)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getPropertyNames](ITHit.WebDAV.Server.IHierarchyItem#getpropertynames)*

*Defined in IHierarchyItem.d.ts:135*

Gets names of all properties for this item.

#####
*__remarks__*:   

Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.

**Returns:** `Promise`<`IEnumerable`<[PropertyName](ITHit.WebDAV.Server.PropertyName)>>
Enumerable with available property names.

___
<a id="moveto"></a>

###  moveTo

▸ **moveTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[moveTo](ITHit.WebDAV.Server.IHierarchyItem#moveto)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[moveTo](ITHit.WebDAV.Server.IHierarchyItem#moveto)*

*Defined in IHierarchyItem.d.ts:102*

Moves this item to the destination folder under a new name.

#####
*__remarks__*:   
If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) The source or the destination item was locked and client did not provide lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases. Possible status value is if destination folder doesn't exist.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](ITHit.WebDAV.Server.IItemCollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  If some items fail to copy but operation in whole shall be continued, add information about the error into <paramref name="multistatus" /> using [addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `Promise`<`void`>
.

___
<a id="updateproperties"></a>

###  updateProperties

▸ **updateProperties**(setProps: *`IList`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)>*, delProps: *`IList`<[PropertyName](ITHit.WebDAV.Server.PropertyName)>*, multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties)*

*Overrides [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties)*

*Defined in IHierarchyItem.d.ts:162*

Adds, modifies and removes properties for this item.

#####
*__remarks__*:   

In your [updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties) implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   [IAclHierarchyItem.setOwner](ITHit.WebDAV.Server.Acl.IAclHierarchyItem#setowner)
  
*   [IAclHierarchyItem.setGroup](ITHit.WebDAV.Server.Acl.IAclHierarchyItem#setgroup)
  
*   [IVersionableItem.setAutoVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#setautoversion)
  
*   [IDeltaVItem.setComment](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#setcomment)
  
*   [IDeltaVItem.setCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#setcreatordisplayname)
  
*   [IPrincipal.setGroupMembers](ITHit.WebDAV.Server.Acl.IPrincipal#setgroupmembers)
  
*   [updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties)
  
Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status [DavStatus.FAILED_DEPENDENCY](ITHit.WebDAV.Server.DavStatus#failed_dependency)

The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) .

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This item was locked and client did not provide lock token.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) The exception shall contain statuses for all properties that failed to update. Typical property error statuses: \- the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties. \- indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| setProps | `IList`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)> |  List of properties to be set. |
| delProps | `IList`<[PropertyName](ITHit.WebDAV.Server.PropertyName)> |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) , add information about the error into <paramref name="multistatus" /> using [addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `Promise`<`void`>
.

___

