[ithit.webdav.server](Home) > [DeltaV](ITHit.WebDAV.Server.DeltaV) > [IVersionableItem](ITHit.WebDAV.Server.DeltaV.IVersionableItem)

# Interface: IVersionableItem

This interface must be implemented on items that support versioning.

 *__remarks__*: 

By default items in the repository are not under version control. When item is being put under version control engine calls [putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) method passing true as a parameter. In your [putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) implementation you must create a new version. The content and properties of the new version must be copied from this item. After the call to [putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) [versionHistory](ITHit.WebDAV.Server.DeltaV.IVersionableItem#versionhistory) property must point to the object implementing [IHistory](ITHit.WebDAV.Server.DeltaV.IHistory) interface that will contain single version. The [isCheckedOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#ischeckedout) property must return false.
 

 *__remarks__*: 

If item is under version control it mast always have at last one version in its versions list.
 

 *__remarks__*: 

After the item had been put under version control client can issue checkout command. In your [checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout) implementation you will mark item as checked-out and allow item modifications. When item is in check-out state WebDAV client can issue commands updating item contents and properties.
 

 *__remarks__*: 

Finally client issues check-in command or discards changes issuing uncheck-out command. In your [checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) implementation you will create a new version. The content and properties of the new version must be copied from this item. The item must be marked as checked-in. In your [unCheckOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#uncheckout) implementation you will discard changes and restore pre-checkout state. Content and properties must be copied from current version to this item. The item must be marked as checked-in.
 

 *__remarks__*: 

The typical versioning workflow:

1.  Engine calls [IVersionableItem.putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol). Create new version, copy content and properties from this item to new version.
2.  Engine calls [IVersionableItem.checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout). Mark item as checked-out.
3.  Engine calls [IContent.write](ITHit.WebDAV.Server.IContent#write) or [IHierarchyItem.updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties). Modify item content and properties.
4.  Engine calls [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) or [IVersionableItem.unCheckOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#uncheckout). For [checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) - create new version, copy content and properties from this item to new version. For [unCheckOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#uncheckout) - copy content and properties from current version to this item. Mark item as checked-in.
 

 *__remarks__*: 

In your [updateToVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#updatetoversion) implementation you will create a new version and copy content and properties from [IVersion](ITHit.WebDAV.Server.DeltaV.IVersion) passed as a parameter to new version. You will also replace content and properties of this item. The new created version becomes current version. The [updateToVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#updatetoversion) method can only be called when item is in check-in state.
 

 *__remarks__*: 

When item is being removed from version control engine calls [putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) method passing false as a parameter. In your implementation you will usually delete all versions. [versionHistory](ITHit.WebDAV.Server.DeltaV.IVersionableItem#versionhistory) property must return @b null after this call.
 

## Hierarchy

↳  [IDeltaVItem](ITHit.WebDAV.Server.DeltaV.IDeltaVItem)

**↳ IVersionableItem**

## Index

### Properties

* [created](ITHit.WebDAV.Server.DeltaV.IVersionableItem#created)
* [isAutoCheckedOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#isautocheckedout)
* [isCheckedOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#ischeckedout)
* [modified](ITHit.WebDAV.Server.DeltaV.IVersionableItem#modified)
* [name](ITHit.WebDAV.Server.DeltaV.IVersionableItem#name)
* [path](ITHit.WebDAV.Server.DeltaV.IVersionableItem#path)
* [versionHistory](ITHit.WebDAV.Server.DeltaV.IVersionableItem#versionhistory)

### Methods

* [checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin)
* [checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout)
* [copyTo](ITHit.WebDAV.Server.DeltaV.IVersionableItem#copyto)
* [delete](ITHit.WebDAV.Server.DeltaV.IVersionableItem#delete)
* [getAutoVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#getautoversion)
* [getComment](ITHit.WebDAV.Server.DeltaV.IVersionableItem#getcomment)
* [getCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IVersionableItem#getcreatordisplayname)
* [getProperties](ITHit.WebDAV.Server.DeltaV.IVersionableItem#getproperties)
* [getPropertyNames](ITHit.WebDAV.Server.DeltaV.IVersionableItem#getpropertynames)
* [moveTo](ITHit.WebDAV.Server.DeltaV.IVersionableItem#moveto)
* [putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol)
* [setAutoVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#setautoversion)
* [setComment](ITHit.WebDAV.Server.DeltaV.IVersionableItem#setcomment)
* [setCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IVersionableItem#setcreatordisplayname)
* [unCheckOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#uncheckout)
* [updateProperties](ITHit.WebDAV.Server.DeltaV.IVersionableItem#updateproperties)
* [updateToVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#updatetoversion)

---

## Properties

<a id="created"></a>

###  created

**● created**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[created](ITHit.WebDAV.Server.IHierarchyItem#created)*

*Defined in IHierarchyItem.ts:32*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

___
<a id="isautocheckedout"></a>

###  isAutoCheckedOut

**● isAutoCheckedOut**: *`boolean`*

*Defined in DeltaV/IVersionableItem.ts:72*

Gets a value indicating whether the item was check-out automatically by engine without explicit request from client.

 *__remarks__*: 

Before checking-out the engine sets this property. When item is being unlocked engine reads this property and calls [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) if necessary. This property is required for auto-versioning. This property shall not throw exceptions.
 

___
<a id="ischeckedout"></a>

###  isCheckedOut

**● isCheckedOut**: *`boolean`*

*Defined in DeltaV/IVersionableItem.ts:62*

Gets a value indicating whether the item is in checked-in or checked-out state.

 
 *__value__*: Boolean value indicating if item is in checked-out state.
 

 *__remarks__*: 

This property is used for precondition checking and shall not throw exceptions.
 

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

The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath) property and attach it to url returned by [path](ITHit.WebDAV.Server.DeltaV.IVersionableItem#path) property.
 

 *__remarks__*: 

Every part of the path (between '/' characters) shall be encoded,
 

___
<a id="versionhistory"></a>

###  versionHistory

**● versionHistory**: *[IHistory](ITHit.WebDAV.Server.DeltaV.IHistory)*

*Defined in DeltaV/IVersionableItem.ts:55*

Current item version history. Null, if item is not under version control.

 
 *__value__*: Item implementing [IHistory](ITHit.WebDAV.Server.DeltaV.IHistory) interface or null if item is not under version control.
 

 *__remarks__*: 

If item is under version control it always has at last one version in its versions list. This property is used for precondition checking and shall not throw exceptions.
 

___

## Methods

<a id="checkin"></a>

###  checkIn

▸ **checkIn**(): `Promise`<`string`>

*Defined in DeltaV/IVersionableItem.ts:88*

Creates new version. Copies all properties and content from this item.

 *__remarks__*: 

 

 
 *__exception__*: LockedException This item was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: MultistatusException Errors has occurred during processing of the subtree.
 

 
 *__exception__*: DavException In other cases.
 

 *__remarks__*: 

In your implementation you must create a new version. The content and properties of the new version must be copied from this item.
 

 *__remarks__*: 

After the call to this method method [IHistory.getCurrentVersion](ITHit.WebDAV.Server.DeltaV.IHistory#getcurrentversion) must return the created version.
 

**Returns:** `Promise`<`string`>
Url of the newly created version.

___
<a id="checkout"></a>

###  checkOut

▸ **checkOut**(isAutoCheckOut: *`boolean`*): `Promise`<`void`>

*Defined in DeltaV/IVersionableItem.ts:101*

Allow modifications to the content and properties of this version-controlled item.

 
 *__exception__*: LockedException This item was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: MultistatusException Errors has occurred during processing of the subtree.
 

 
 *__exception__*: DavException In other cases.
 

 *__remarks__*: 

In your [IVersionableItem.checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout) implementation you will mark item as checked-out and allow item modifications. When item is in check-out state WebDAV client can issue commands updating item contents and properties.
 

**Parameters:**

| Name | Type |
| ------ | ------ |
| isAutoCheckOut | `boolean` |

**Returns:** `Promise`<`void`>

___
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
<a id="getautoversion"></a>

###  getAutoVersion

▸ **getAutoVersion**(): `Promise`<[AutoVersion](ITHit.WebDAV.Server.DeltaV.AutoVersion)>

*Defined in DeltaV/IVersionableItem.ts:148*

Retrieves property which determines how checked-in item responds to WebDAV client attempts to modify its content or properties.

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: DavException In other cases.
 

**Returns:** `Promise`<[AutoVersion](ITHit.WebDAV.Server.DeltaV.AutoVersion)>
One of {@link AutoVersion} enum values.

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
<a id="putunderversioncontrol"></a>

###  putUnderVersionControl

▸ **putUnderVersionControl**(enable: *`boolean`*): `Promise`<`void`>

*Defined in DeltaV/IVersionableItem.ts:173*

Puts or removes current item from version control.

 *__remarks__*: 

By default items in the repository are not under version control. When item is being put under version control engine calls {@link PutUnderVersionControl} method passing true as a parameter. In your {@link PutUnderVersionControl} implementation you must create a new version. The content and properties of the new version must be copied from this item. After the call to {@link PutUnderVersionControl} {@link VersionHistory} property must point to the object implementing [IHistory](ITHit.WebDAV.Server.DeltaV.IHistory) interface that will contain single version. The {@link IsCheckedOut} property must return @b false;
 

 *__remarks__*: 

If item is under version control it mast always have at last one version in its versions list.
 

 *__remarks__*: 

If [DavEngine.autoPutUnderVersionControl](ITHit.WebDAV.Server.DavEngine#autoputunderversioncontrol) is true and item is not under version control prior to any item content or properties update [IVersionableItem.putUnderVersionControl](ITHit.WebDAV.Server.DeltaV.IVersionableItem#putunderversioncontrol) will be called.
 

 *__remarks__*: 

When item is being removed from version control engine calls {@link PutUnderVersionControl} method passing @b false as a parameter. In your implementation you will usually delete all versions. {@link VersionHistory} property must return null after this call.
 

 
 *__exception__*: LockedException This item was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: MultistatusException Errors has occurred during processing of the subtree.
 

 
 *__exception__*: DavException In other cases.
 

**Parameters:**

| Name | Type |
| ------ | ------ |
| enable | `boolean` |

**Returns:** `Promise`<`void`>

___
<a id="setautoversion"></a>

###  setAutoVersion

▸ **setAutoVersion**(value: *[AutoVersion](ITHit.WebDAV.Server.DeltaV.AutoVersion)*): `Promise`<`void`>

*Defined in DeltaV/IVersionableItem.ts:139*

Sets property which determines how checked-in item responds to WebDAV client attempts to modify its content or properties.

 
 *__exception__*: LockedException This item was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: DavException In other cases.
 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| value | [AutoVersion](ITHit.WebDAV.Server.DeltaV.AutoVersion) |  One of [AutoVersion](ITHit.WebDAV.Server.DeltaV.AutoVersion) enum values. |

**Returns:** `Promise`<`void`>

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
<a id="uncheckout"></a>

###  unCheckOut

▸ **unCheckOut**(): `Promise`<`void`>

*Defined in DeltaV/IVersionableItem.ts:114*

Cancels the checkout and restores the pre-checkout state of the version-controlled item.

 *__remarks__*: 

In your {@link UnCheckOut} implementation you will discard changes and restore pre-checkout state. Content and properties must be copied from current version to this item. The item must be marked as checked-in.
 

 
 *__exception__*: LockedException This item was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: MultistatusException Errors has occurred during processing of the subtree.
 

 
 *__exception__*: DavException In other cases.
 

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
<a id="updatetoversion"></a>

###  updateToVersion

▸ **updateToVersion**(version: *[IVersion](ITHit.WebDAV.Server.DeltaV.IVersion)*): `Promise`<`void`>

*Defined in DeltaV/IVersionableItem.ts:128*

Updates content and properties of the item to those identified by @paramref version parameter.

 *__remarks__*: 

In your {@link UpdateToVersion} implementation you will create a new version and copy content and properties from [IVersion](ITHit.WebDAV.Server.DeltaV.IVersion) passed as a parameter to new version. You will also replace content and properties of this item. The new created version becomes current version.
 

 *__remarks__*: 

The {@link UpdateToVersion} method can only be called when item is in check-in state.
 

 
 *__exception__*: LockedException This item was locked. Client did not provide the lock token.
 

 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 

 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 

 
 *__exception__*: MultistatusException Errors has occurred during processing of the subtree.
 

 
 *__exception__*: DavException In other cases.
 

**Parameters:**

| Name | Type |
| ------ | ------ |
| version | [IVersion](ITHit.WebDAV.Server.DeltaV.IVersion) |

**Returns:** `Promise`<`void`>

___

