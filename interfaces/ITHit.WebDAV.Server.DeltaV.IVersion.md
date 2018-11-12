[ithit.webdav.server](Home) > [DeltaV](ITHit.WebDAV.Server.DeltaV) > [IVersion](ITHit.WebDAV.Server.DeltaV.IVersion)

# Interface: IVersion

Represents single item version.

 *__remarks__*: 

Defines the properties and methods that item version must implement. In addition to methods and properties provided by [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem) this interface also provides methods for getting version name, next version and previous version.
 

 *__remarks__*: 

Usually you will implement IVersion interface for your file version objects together with [IFile](ITHit.WebDAV.Server.Class1.IFile) interface. While @b IFile interface is optional for file versions it may be useful if your DeltaV client application will request content of the file version. In this case [IContent.read](ITHit.WebDAV.Server.IContent#read), [IContent.contentLength](ITHit.WebDAV.Server.IContent#contentlength) and [IContent.contentType](ITHit.WebDAV.Server.IContent#contenttype) members of the [IFile](ITHit.WebDAV.Server.Class1.IFile) interface will be requested by the engine. Copying, moving, updating properties and content is not allowed for a version, your [IHierarchyItem.copyTo](ITHit.WebDAV.Server.IHierarchyItem#copyto), [IHierarchyItem.moveTo](ITHit.WebDAV.Server.IHierarchyItem#moveto), [IHierarchyItem.updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties) and [IContent.write](ITHit.WebDAV.Server.IContent#write) implementations must throw [DavException](ITHit.WebDAV.Server.DavException) with status [DavStatus.NOT\_ALLOWED](ITHit.WebDAV.Server.DavStatus#not_allowed).
 

 *__remarks__*: 

Generally from your [versionName](ITHit.WebDAV.Server.DeltaV.IVersion#versionname) implementation you can return any string suitable for displaying to user as a version or the hierarchy item. This string must be unique among versions for this hierarchy item. Usually you will return “1”, “2”, etc or “3.1”, “3.4”, etc.
 

 *__remarks__*: 

[getSuccessor](ITHit.WebDAV.Server.DeltaV.IVersion#getsuccessor) and [getPredecessor](ITHit.WebDAV.Server.DeltaV.IVersion#getpredecessor) methods of this interface return next and previous version for the item. The [getVersionableItem](ITHit.WebDAV.Server.DeltaV.IVersion#getversionableitem) method returns the hierarchy item (usually file) to which this version belongs.
 

## Hierarchy

↳  [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem)

**↳ IVersion**

## Index

### Properties

* [created](ITHit.WebDAV.Server.DeltaV.IVersion#created)
* [modified](ITHit.WebDAV.Server.DeltaV.IVersion#modified)
* [name](ITHit.WebDAV.Server.DeltaV.IVersion#name)
* [path](ITHit.WebDAV.Server.DeltaV.IVersion#path)
* [versionName](ITHit.WebDAV.Server.DeltaV.IVersion#versionname)

### Methods

* [copyTo](ITHit.WebDAV.Server.DeltaV.IVersion#copyto)
* [delete](ITHit.WebDAV.Server.DeltaV.IVersion#delete)
* [getComment](ITHit.WebDAV.Server.DeltaV.IVersion#getcomment)
* [getCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IVersion#getcreatordisplayname)
* [getPredecessor](ITHit.WebDAV.Server.DeltaV.IVersion#getpredecessor)
* [getProperties](ITHit.WebDAV.Server.DeltaV.IVersion#getproperties)
* [getPropertyNames](ITHit.WebDAV.Server.DeltaV.IVersion#getpropertynames)
* [getSuccessor](ITHit.WebDAV.Server.DeltaV.IVersion#getsuccessor)
* [getVersionableItem](ITHit.WebDAV.Server.DeltaV.IVersion#getversionableitem)
* [moveTo](ITHit.WebDAV.Server.DeltaV.IVersion#moveto)
* [setComment](ITHit.WebDAV.Server.DeltaV.IVersion#setcomment)
* [setCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IVersion#setcreatordisplayname)
* [updateProperties](ITHit.WebDAV.Server.DeltaV.IVersion#updateproperties)

---

## Properties

<a id="created"></a>

###  created

**● created**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[created](ITHit.WebDAV.Server.IHierarchyItem#created)*

*Defined in IHierarchyItem.ts:32*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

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

The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath) property and attach it to url returned by [path](ITHit.WebDAV.Server.DeltaV.IVersion#path) property.
 

 *__remarks__*: 

Every part of the path (between '/' characters) shall be encoded,
 

___
<a id="versionname"></a>

###  versionName

**● versionName**: *`string`*

*Defined in DeltaV/IVersion.ts:33*

Name of the version.

 
 *__value__*: Name of the version.
 

 *__remarks__*: 

Must be unique among version items for a given hierarchy item. This string is intended for display for a user.
 

___

## Methods

<a id="copyto"></a>

###  copyTo

▸ **copyTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[copyTo](ITHit.WebDAV.Server.IHierarchyItem#copyto)*

*Defined in IHierarchyItem.ts:76*

Creates a copy of this item with a new name in the destination folder.

 
 *__exception__*: LockedException Destination item was locked and client did not provide lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.
 

 
 *__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) if destination folder doesn't exist.
 

 *__remarks__*: 

If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error @paramref multistatus container.
 

 *__remarks__*: 

A CopyTo method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.
 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](ITHit.WebDAV.Server.IItemCollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . |

**Returns:** `void`

___
<a id="delete"></a>

###  delete

▸ **delete**(multistatus: *`Error`*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[delete](ITHit.WebDAV.Server.IHierarchyItem#delete)*

*Defined in IHierarchyItem.ts:112*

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
<a id="getcomment"></a>

###  getComment

▸ **getComment**(): `Promise`<`string`>

*Inherited from [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem).[getComment](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#getcomment)*

*Defined in DeltaV/IDeltaVItem.ts:34*

Retrieves a brief comment about a file that is suitable for presentation to a user.

 *__remarks__*: 

Comment can be used to indicate why that version was created.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: DavException In other cases.
 

**Returns:** `Promise`<`string`>
Comment string.

___
<a id="getcreatordisplayname"></a>

###  getCreatorDisplayName

▸ **getCreatorDisplayName**(): `Promise`<`string`>

*Inherited from [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem).[getCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#getcreatordisplayname)*

*Defined in DeltaV/IDeltaVItem.ts:56*

Retrieves display name of the user that created this item.

 *__remarks__*: 

Retrieves description of the creator of the file that is suitable for presentation to a user. Can be used to indicate who created that version.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: DavException In other cases.
 

**Returns:** `Promise`<`string`>
String representing author name.

___
<a id="getpredecessor"></a>

###  getPredecessor

▸ **getPredecessor**(): `Promise`<[IVersion](ITHit.WebDAV.Server.DeltaV.IVersion)>

*Defined in DeltaV/IVersion.ts:51*

Previous version or null if no previous version exists.

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: DavException In other cases.
 

**Returns:** `Promise`<[IVersion](ITHit.WebDAV.Server.DeltaV.IVersion)>
Version item representing previous version in the list of versions or null if no previous version
exists.

___
<a id="getproperties"></a>

###  getProperties

▸ **getProperties**(props: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*, allprop: *`boolean`*): `Promise`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getProperties](ITHit.WebDAV.Server.IHierarchyItem#getproperties)*

*Defined in IHierarchyItem.ts:123*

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

*Defined in IHierarchyItem.ts:131*

Gets names of all properties for this item.

 *__remarks__*: 

Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.
 

**Returns:** `Promise`<[PropertyName](ITHit.WebDAV.Server.PropertyName)[]>
Enumerable with available property names.

___
<a id="getsuccessor"></a>

###  getSuccessor

▸ **getSuccessor**(): `Promise`<[IVersion](ITHit.WebDAV.Server.DeltaV.IVersion)>

*Defined in DeltaV/IVersion.ts:42*

Next version or null if no next version exists.

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: DavException In other cases.
 

**Returns:** `Promise`<[IVersion](ITHit.WebDAV.Server.DeltaV.IVersion)>
Version item representing next version
in the list of versions or null if no next version exists.

___
<a id="getversionableitem"></a>

###  getVersionableItem

▸ **getVersionableItem**(): `Promise`<[IVersionableItem](ITHit.WebDAV.Server.DeltaV.IVersionableItem)>

*Defined in DeltaV/IVersion.ts:57*

Hierarchy item for this version.

 
 *__value__*: Hierarchy item for this version.
 

**Returns:** `Promise`<[IVersionableItem](ITHit.WebDAV.Server.DeltaV.IVersionableItem)>

___
<a id="moveto"></a>

###  moveTo

▸ **moveTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[moveTo](ITHit.WebDAV.Server.IHierarchyItem#moveto)*

*Defined in IHierarchyItem.ts:96*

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
<a id="setcomment"></a>

###  setComment

▸ **setComment**(comment: *`string`*): `Promise`<`void`>

*Inherited from [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem).[setComment](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#setcomment)*

*Defined in DeltaV/IDeltaVItem.ts:25*

Sets a brief comment about a file that is suitable for presentation to a user.

 *__remarks__*: 

Comment can be used to indicate why that version was created.
 

 
 *__exception__*: LockedException This folder was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: DavException In other cases.
 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| comment | `string` |  Comment string. |

**Returns:** `Promise`<`void`>

___
<a id="setcreatordisplayname"></a>

###  setCreatorDisplayName

▸ **setCreatorDisplayName**(creatorDisplayName: *`string`*): `Promise`<`void`>

*Inherited from [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem).[setCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#setcreatordisplayname)*

*Defined in DeltaV/IDeltaVItem.ts:46*

Sets display name of the user that created this item.

 *__remarks__*: 

Sets description of the creator of the file that is suitable for presentation to a user. Can be used to indicate who created that version.
 

 
 *__exception__*: LockedException This folder was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: DavException In other cases.
 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| creatorDisplayName | `string` |  String representing author name. |

**Returns:** `Promise`<`void`>

___
<a id="updateproperties"></a>

###  updateProperties

▸ **updateProperties**(setProps: *[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]*, delProps: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties)*

*Defined in IHierarchyItem.ts:171*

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
 

 *__remarks__*: 

The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) .
 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| setProps | [PropertyValue](ITHit.WebDAV.Server.PropertyValue)[] |  List of properties to be set. |
| delProps | [PropertyName](ITHit.WebDAV.Server.PropertyName)[] |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | `Error` |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) , add information about the error into @paramref multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception) . In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `void`

___

