[ithit.webdav.server](../wiki) > [DeltaV](deltav) > [IVersionableItem](deltav.iversionableitem)

# Interface: IVersionableItem

This interface must be implemented on items that support versioning.
*__remarks__*: By default items in the repository are not under version control. When item is being put under version control engine calls {@link PutUnderVersionControl} method passing true as a parameter. In your {@link PutUnderVersionControl} implementation you must create a new version. The content and properties of the new version must be copied from this item. After the call to {@link PutUnderVersionControl} [VersionHistory](deltav.iversionableitem#versionhistory) property must point to the object implementing [IHistory](deltav.ihistory) interface that will contain single version. The [IsCheckedOut](deltav.iversionableitem#ischeckedout) property must return false.

*__remarks__*: If item is under version control it mast always have at last one version in its versions list.

*__remarks__*: After the item had been put under version control client can issue checkout command. In your [CheckOut](deltav.autoversion#checkout) implementation you will mark item as checked-out and allow item modifications. When item is in check-out state WebDAV client can issue commands updating item contents and properties.

*__remarks__*: Finally client issues check-in command or discards changes issuing uncheck-out command. In your {@link CheckIn} implementation you will create a new version. The content and properties of the new version must be copied from this item. The item must be marked as checked-in. In your {@link UnCheckOut} implementation you will discard changes and restore pre-checkout state. Content and properties must be copied from current version to this item. The item must be marked as checked-in.

*__remarks__*: The typical versioning workflow:

1.  Engine calls {@link IVersionableItem.PutUnderVersionControl}. Create new version, copy content and properties from this item to new version.
2.  Engine calls {@link IVersionableItem.CheckOut}. Mark item as checked-out.
3.  Engine calls [IContent.Write](icontent#write) or [IHierarchyItem.UpdateProperties](ihierarchyitem#updateproperties). Modify item content and properties.
4.  Engine calls {@link IVersionableItem.CheckIn} or {@link IVersionableItem.UnCheckOut}. For {@link CheckIn} - create new version, copy content and properties from this item to new version. For {@link UnCheckOut} - copy content and properties from current version to this item. Mark item as checked-in.

*__remarks__*: In your {@link UpdateToVersion} implementation you will create a new version and copy content and properties from [IVersion](deltav.iversion) passed as a parameter to new version. You will also replace content and properties of this item. The new created version becomes current version. The {@link UpdateToVersion} method can only be called when item is in check-in state.

*__remarks__*: When item is being removed from version control engine calls {@link PutUnderVersionControl} method passing false as a parameter. In your implementation you will usually delete all versions. [VersionHistory](deltav.iversionableitem#versionhistory) property must return @b null after this call.

## Hierarchy

↳  [IDeltaVItem](deltav.ideltavitem)

**↳ IVersionableItem**

## Index

### Properties

* [Created](deltav.iversionableitem#created)
* [IsAutoCheckedOut](deltav.iversionableitem#isautocheckedout)
* [IsCheckedOut](deltav.iversionableitem#ischeckedout)
* [Modified](deltav.iversionableitem#modified)
* [Name](deltav.iversionableitem#name)
* [Path](deltav.iversionableitem#path)
* [VersionHistory](deltav.iversionableitem#versionhistory)

### Methods

* [CheckInAsync](deltav.iversionableitem#checkinasync)
* [CheckOutAsync](deltav.iversionableitem#checkoutasync)
* [CopyTo](deltav.iversionableitem#copyto)
* [Delete](deltav.iversionableitem#delete)
* [GetAutoVersionAsync](deltav.iversionableitem#getautoversionasync)
* [GetComment](deltav.iversionableitem#getcomment)
* [GetCreatorDisplayName](deltav.iversionableitem#getcreatordisplayname)
* [GetProperties](deltav.iversionableitem#getproperties)
* [GetPropertyNames](deltav.iversionableitem#getpropertynames)
* [MoveTo](deltav.iversionableitem#moveto)
* [PutUnderVersionControlAsync](deltav.iversionableitem#putunderversioncontrolasync)
* [SetAutoVersionAsync](deltav.iversionableitem#setautoversionasync)
* [SetComment](deltav.iversionableitem#setcomment)
* [SetCreatorDisplayName](deltav.iversionableitem#setcreatordisplayname)
* [UnCheckOutAsync](deltav.iversionableitem#uncheckoutasync)
* [UpdateProperties](deltav.iversionableitem#updateproperties)
* [UpdateToVersionAsync](deltav.iversionableitem#updatetoversionasync)

---

## Properties

<a id="created"></a>

###  Created

**● Created**: *`Date`*

*Inherited from [IHierarchyItem](ihierarchyitem).[Created](ihierarchyitem#created)*

*Defined in IHierarchyItem.ts:29*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

___
<a id="isautocheckedout"></a>

###  IsAutoCheckedOut

**● IsAutoCheckedOut**: *`boolean`*

*Defined in DeltaV.module/IVersionableItem.ts:173*

Gets a value indicating whether the item was check-out automatically by engine without explicit request from client.
*__remarks__*: Before checking-out the engine sets this property. When item is being unlocked engine reads this property and calls {@link IVersionableItem.CheckIn} if necessary. This property is required for auto-versioning. This property shall not throw exceptions.

___
<a id="ischeckedout"></a>

###  IsCheckedOut

**● IsCheckedOut**: *`boolean`*

*Defined in DeltaV.module/IVersionableItem.ts:138*

Gets a value indicating whether the item is in checked-in or checked-out state.
*__value__*: Boolean value indicating if item is in checked-out state.

*__remarks__*: This property is used for precondition checking and shall not throw exceptions.

___
<a id="modified"></a>

###  Modified

**● Modified**: *`Date`*

*Inherited from [IHierarchyItem](ihierarchyitem).[Modified](ihierarchyitem#modified)*

*Defined in IHierarchyItem.ts:36*

Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).
*__remarks__*: Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.

___
<a id="name"></a>

###  Name

**● Name**: *`string`*

*Inherited from [IHierarchyItem](ihierarchyitem).[Name](ihierarchyitem#name)*

*Defined in IHierarchyItem.ts:24*

Gets the name of the item in repository.

___
<a id="path"></a>

###  Path

**● Path**: *`string`*

*Inherited from [IHierarchyItem](ihierarchyitem).[Path](ihierarchyitem#path)*

*Defined in IHierarchyItem.ts:168*

Unique item path in the repository relative to storage root.
*__remarks__*: The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.ApplicationPath](extensibility.davrequest#applicationpath) property and attach it to url returned by [Path](deltav.iversionableitem#path) property.

*__remarks__*: Every part of the path (between '/' characters) shall be encoded,

*__property__*: String representing relative item path in the repository.

___
<a id="versionhistory"></a>

###  VersionHistory

**● VersionHistory**: *[IHistory](deltav.ihistory)*

*Defined in DeltaV.module/IVersionableItem.ts:55*

Current item version history. Null, if item is not under version control.
*__value__*: Item implementing [IHistory](deltav.ihistory) interface or null if item is not under version control.

*__remarks__*: If item is under version control it always has at last one version in its versions list. This property is used for precondition checking and shall not throw exceptions.

___

## Methods

<a id="checkinasync"></a>

###  CheckInAsync

▸ **CheckInAsync**(): `Promise`<`string`>

*Defined in DeltaV.module/IVersionableItem.ts:71*

Creates new version. Copies all properties and content from this item.
*__remarks__*: 

*__exception__*: LockedException This item was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occurred during processing of the subtree.

*__exception__*: DavException In other cases.

*__remarks__*: In your implementation you must create a new version. The content and properties of the new version must be copied from this item.

*__remarks__*: After the call to this method method [IHistory.GetCurrentVersion](deltav.ihistory#getcurrentversion) must return the created version.

**Returns:** `Promise`<`string`>
Url of the newly created version.

___
<a id="checkoutasync"></a>

###  CheckOutAsync

▸ **CheckOutAsync**(isAutoCheckOut: *`boolean`*): `Promise`<`void`>

*Defined in DeltaV.module/IVersionableItem.ts:84*

Allow modifications to the content and properties of this version-controlled item.
*__exception__*: LockedException This item was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occurred during processing of the subtree.

*__exception__*: DavException In other cases.

*__remarks__*: In your {@link IVersionableItem.CheckOut} implementation you will mark item as checked-out and allow item modifications. When item is in check-out state WebDAV client can issue commands updating item contents and properties.

**Parameters:**

| Param | Type |
| ------ | ------ |
| isAutoCheckOut | `boolean` |

**Returns:** `Promise`<`void`>

___
<a id="copyto"></a>

###  CopyTo

▸ **CopyTo**(destFolder: *[IItemCollection](iitemcollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ihierarchyitem).[CopyTo](ihierarchyitem#copyto)*

*Defined in IHierarchyItem.ts:61*

Creates a copy of this item with a new name in the destination folder.
*__exception__*: LockedException Destination item was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](davstatus#conflict) if destination folder doesn't exist.

*__remarks__*: If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error @paramref multistatus container.

*__remarks__*: A CopyTo method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string, DavException)} . |

**Returns:** `void`

___
<a id="delete"></a>

###  Delete

▸ **Delete**(multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ihierarchyitem).[Delete](ihierarchyitem#delete)*

*Defined in IHierarchyItem.ts:97*

Deletes this item.
*__exception__*: LockedException This item or its parent was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](davstatus#conflict) if destination folder doesn't exist.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| multistatus | `Error` |  If some items fail to delete but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,DavException)} . |

**Returns:** `void`

___
<a id="getautoversionasync"></a>

###  GetAutoVersionAsync

▸ **GetAutoVersionAsync**(): `Promise`<[AutoVersion](deltav.autoversion)>

*Defined in DeltaV.module/IVersionableItem.ts:131*

Retrieves property which determines how checked-in item responds to WebDAV client attempts to modify its content or properties.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<[AutoVersion](deltav.autoversion)>
One of {@link AutoVersion} enum values.

___
<a id="getcomment"></a>

###  GetComment

▸ **GetComment**(): `Promise`<`string`>

*Inherited from [IDeltaVItem](deltav.ideltavitem).[GetComment](deltav.ideltavitem#getcomment)*

*Defined in DeltaV.module/IDeltaVItem.ts:34*

Retrieves a brief comment about a file that is suitable for presentation to a user.
*__remarks__*: Comment can be used to indicate why that version was created.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<`string`>
Comment string.

___
<a id="getcreatordisplayname"></a>

###  GetCreatorDisplayName

▸ **GetCreatorDisplayName**(): `Promise`<`string`>

*Inherited from [IDeltaVItem](deltav.ideltavitem).[GetCreatorDisplayName](deltav.ideltavitem#getcreatordisplayname)*

*Defined in DeltaV.module/IDeltaVItem.ts:56*

Retrieves display name of the user that created this item.
*__remarks__*: Retrieves description of the creator of the file that is suitable for presentation to a user. Can be used to indicate who created that version.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<`string`>
String representing author name.

___
<a id="getproperties"></a>

###  GetProperties

▸ **GetProperties**(props: *`IList`<[PropertyName](propertyname)>*, allprop: *`boolean`*): `IEnumerable`<[PropertyValue](propertyvalue)>

*Inherited from [IHierarchyItem](ihierarchyitem).[GetProperties](ihierarchyitem#getproperties)*

*Defined in IHierarchyItem.ts:109*

Gets values of all properties or selected properties for this item.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| props | `IList`<[PropertyName](propertyname)> |  with property names which values are requested by WebDAV client. If a property does not exist for this hierarchy item then the property value shall not be returned. |
| allprop | `boolean` |  If it is true it means that besides properties listed in @paramref props you need to return all properties you think may be useful to client. |

**Returns:** `IEnumerable`<[PropertyValue](propertyvalue)>
Enumerable with property values.

___
<a id="getpropertynames"></a>

###  GetPropertyNames

▸ **GetPropertyNames**(): `IEnumerable`<[PropertyName](propertyname)>

*Inherited from [IHierarchyItem](ihierarchyitem).[GetPropertyNames](ihierarchyitem#getpropertynames)*

*Defined in IHierarchyItem.ts:117*

Gets names of all properties for this item.
*__remarks__*: Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.

**Returns:** `IEnumerable`<[PropertyName](propertyname)>
Enumerable with available property names.

___
<a id="moveto"></a>

###  MoveTo

▸ **MoveTo**(destFolder: *[IItemCollection](iitemcollection)*, destName: *`string`*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ihierarchyitem).[MoveTo](ihierarchyitem#moveto)*

*Defined in IHierarchyItem.ts:81*

Moves this item to the destination folder under a new name.
*__exception__*: LockedException The source or the destination item was locked and client did not provide lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](davstatus#conflict) if destination folder doesn't exist.

*__remarks__*: If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| multistatus | `Error` |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,DavException)} . |

**Returns:** `void`

___
<a id="putunderversioncontrolasync"></a>

###  PutUnderVersionControlAsync

▸ **PutUnderVersionControlAsync**(enable: *`boolean`*): `Promise`<`void`>

*Defined in DeltaV.module/IVersionableItem.ts:163*

Puts or removes current item from version control.
*__remarks__*: By default items in the repository are not under version control. When item is being put under version control engine calls {@link PutUnderVersionControl} method passing true as a parameter. In your {@link PutUnderVersionControl} implementation you must create a new version. The content and properties of the new version must be copied from this item. After the call to {@link PutUnderVersionControl} [VersionHistory](deltav.iversionableitem#versionhistory) property must point to the object implementing [IHistory](deltav.ihistory) interface that will contain single version. The [IsCheckedOut](deltav.iversionableitem#ischeckedout) property must return @b false;

*__remarks__*: If item is under version control it mast always have at last one version in its versions list.

*__remarks__*: If [DavEngine.AutoPutUnderVersionControl](davengine#autoputunderversioncontrol) is true and item is not under version control prior to any item content or properties update {@link IVersionableItem.PutUnderVersionControl} will be called.

*__remarks__*: When item is being removed from version control engine calls {@link PutUnderVersionControl} method passing @b false as a parameter. In your implementation you will usually delete all versions. [VersionHistory](deltav.iversionableitem#versionhistory) property must return null after this call.

*__exception__*: LockedException This item was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occurred during processing of the subtree.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type |
| ------ | ------ |
| enable | `boolean` |

**Returns:** `Promise`<`void`>

___
<a id="setautoversionasync"></a>

###  SetAutoVersionAsync

▸ **SetAutoVersionAsync**(value: *[AutoVersion](deltav.autoversion)*): `Promise`<`void`>

*Defined in DeltaV.module/IVersionableItem.ts:122*

Sets property which determines how checked-in item responds to WebDAV client attempts to modify its content or properties.
*__exception__*: LockedException This item was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| value | [AutoVersion](deltav.autoversion) |  One of [AutoVersion](deltav.autoversion) enum values. |

**Returns:** `Promise`<`void`>

___
<a id="setcomment"></a>

###  SetComment

▸ **SetComment**(comment: *`string`*): `Promise`<`void`>

*Inherited from [IDeltaVItem](deltav.ideltavitem).[SetComment](deltav.ideltavitem#setcomment)*

*Defined in DeltaV.module/IDeltaVItem.ts:25*

Sets a brief comment about a file that is suitable for presentation to a user.
*__remarks__*: Comment can be used to indicate why that version was created.

*__exception__*: LockedException This folder was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| comment | `string` |  Comment string. |

**Returns:** `Promise`<`void`>

___
<a id="setcreatordisplayname"></a>

###  SetCreatorDisplayName

▸ **SetCreatorDisplayName**(creatorDisplayName: *`string`*): `Promise`<`void`>

*Inherited from [IDeltaVItem](deltav.ideltavitem).[SetCreatorDisplayName](deltav.ideltavitem#setcreatordisplayname)*

*Defined in DeltaV.module/IDeltaVItem.ts:46*

Sets display name of the user that created this item.
*__remarks__*: Sets description of the creator of the file that is suitable for presentation to a user. Can be used to indicate who created that version.

*__exception__*: LockedException This folder was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| creatorDisplayName | `string` |  String representing author name. |

**Returns:** `Promise`<`void`>

___
<a id="uncheckoutasync"></a>

###  UnCheckOutAsync

▸ **UnCheckOutAsync**(): `Promise`<`void`>

*Defined in DeltaV.module/IVersionableItem.ts:97*

Cancels the checkout and restores the pre-checkout state of the version-controlled item.
*__remarks__*: In your {@link UnCheckOut} implementation you will discard changes and restore pre-checkout state. Content and properties must be copied from current version to this item. The item must be marked as checked-in.

*__exception__*: LockedException This item was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occurred during processing of the subtree.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<`void`>

___
<a id="updateproperties"></a>

###  UpdateProperties

▸ **UpdateProperties**(setProps: *`IList`<[PropertyValue](propertyvalue)>*, delProps: *`IList`<[PropertyName](propertyname)>*, multistatus: *`Error`*): `void`

*Inherited from [IHierarchyItem](ihierarchyitem).[UpdateProperties](ihierarchyitem#updateproperties)*

*Defined in IHierarchyItem.ts:155*

Adds, modifies and removes properties for this item.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: LockedException This item was locked and client did not provide lock token.

*__exception__*: MultistatusException The exception shall contain statuses for all properties that failed to update. Typical property error statuses:

*   [DavStatus.CONFLICT](davstatus#conflict) \- the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties.
*   [DavStatus.FAILED_DEPENDENCY](davstatus#failed_dependency) \- indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.

*__exception__*: DavException In other cases.

*__remarks__*: In your [IHierarchyItem.UpdateProperties](ihierarchyitem#updateproperties) implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   {@link IAclHierarchyItem.SetOwner(IPrincipal)}
*   {@link IAclHierarchyItem.SetGroup(IPrincipal)}
*   {@link IVersionableItem.SetAutoVersion(AutoVersion)}
*   {@link IDeltaVItem.SetComment(string)}
*   {@link IDeltaVItem.SetCreatorDisplayName(string)}
*   {@link IPrincipal.SetGroupMembers(IList{IPrincipal})}
*   {@link IHierarchyItem.UpdateProperties(IList, IList, MultistatusException)} Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status [DavStatus.FAILED_DEPENDENCY](davstatus#failed_dependency)

*__remarks__*: The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in [DavContextBase.BeforeResponse](davcontextbase#beforeresponse) .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| setProps | `IList`<[PropertyValue](propertyvalue)> |  List of properties to be set. |
| delProps | `IList`<[PropertyName](propertyname)> |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | `Error` |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in [DavContextBase.BeforeResponse](davcontextbase#beforeresponse) , add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,PropertyName,DavException)} . In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `void`

___
<a id="updatetoversionasync"></a>

###  UpdateToVersionAsync

▸ **UpdateToVersionAsync**(version: *[IVersion](deltav.iversion)*): `Promise`<`void`>

*Defined in DeltaV.module/IVersionableItem.ts:111*

Updates content and properties of the item to those identified by @paramref version parameter.
*__remarks__*: In your {@link UpdateToVersion} implementation you will create a new version and copy content and properties from [IVersion](deltav.iversion) passed as a parameter to new version. You will also replace content and properties of this item. The new created version becomes current version.

*__remarks__*: The {@link UpdateToVersion} method can only be called when item is in check-in state.

*__exception__*: LockedException This item was locked. Client did not provide the lock token.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: InsufficientStorageException Quota limit is reached.

*__exception__*: MultistatusException Errors has occurred during processing of the subtree.

*__exception__*: DavException In other cases.

**Parameters:**

| Param | Type |
| ------ | ------ |
| version | [IVersion](deltav.iversion) |

**Returns:** `Promise`<`void`>

___

