[ithit.webdav.server](../wiki) > [L:](l_) > [IVersion](l_.iversion)

# Interface: IVersion

Represents single item version.
*__remarks__*: Defines the properties and methods that item version must implement. In addition to methods and properties provided by [IDeltaVItem](l_.ideltavitem) this interface also provides methods for getting version name, next version and previous version.

*__remarks__*: Usually you will implement IVersion interface for your file version objects together with [IFile](l_.ifile) interface. While @b IFile interface is optional for file versions it may be useful if your DeltaV client application will request content of the file version. In this case {@link IContentAsync.ReadAsync}, {@link IContentAsync.ContentLength} and {@link IContentAsync.ContentType} members of the {@link IFileAsync} interface will be requested by the engine. Copying, moving, updating properties and content is not allowed for a version, your [IHierarchyItem.CopyTo](l_.ihierarchyitem#copyto), {@link IHierarchyItemAsync.MoveToAsync}, {@link IHierarchyItemAsync.UpdatePropertiesAsync} and {@link IContentAsync.WriteAsync} implementations must throw [DavException](l_.davexception) with status [DavStatus.NOT_ALLOWED](l_.davstatus#not_allowed).

*__remarks__*: Generally from your [VersionName](l_.iversion#versionname) implementation you can return any string suitable for displaying to user as a version or the hierarchy item. This string must be unique among versions for this hierarchy item. Usually you will return “1”, “2”, etc or “3.1”, “3.4”, etc.

*__remarks__*: [GetSuccessor](l_.iversion#getsuccessor) and [GetPredecessor](l_.iversion#getpredecessor) methods of this interface return next and previous version for the item. The [GetVersionableItem](l_.iversion#getversionableitem) method returns the hierarchy item (usually file) to which this version belongs.

## Hierarchy

↳  [IDeltaVItem](l_.ideltavitem)

**↳ IVersion**

## Index

### Properties

* [Created](l_.iversion#created)
* [Modified](l_.iversion#modified)
* [Name](l_.iversion#name)
* [Path](l_.iversion#path)
* [VersionName](l_.iversion#versionname)

### Methods

* [CopyTo](l_.iversion#copyto)
* [Delete](l_.iversion#delete)
* [GetComment](l_.iversion#getcomment)
* [GetCreatorDisplayName](l_.iversion#getcreatordisplayname)
* [GetPredecessor](l_.iversion#getpredecessor)
* [GetProperties](l_.iversion#getproperties)
* [GetPropertyNames](l_.iversion#getpropertynames)
* [GetSuccessor](l_.iversion#getsuccessor)
* [GetVersionableItem](l_.iversion#getversionableitem)
* [MoveTo](l_.iversion#moveto)
* [SetComment](l_.iversion#setcomment)
* [SetCreatorDisplayName](l_.iversion#setcreatordisplayname)
* [UpdateProperties](l_.iversion#updateproperties)

---

## Properties

<a id="created"></a>

###  Created

**● Created**: *`Date`*

*Inherited from [IHierarchyItem](l_.ihierarchyitem).[Created](l_.ihierarchyitem#created)*

*Defined in IHierarchyItem.ts:29*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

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
*__remarks__*: The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.ApplicationPath](l_.davrequest#applicationpath) property and attach it to url returned by [Path](l_.iversion#path) property.

*__remarks__*: Every part of the path (between '/' characters) shall be encoded,

*__property__*: String representing relative item path in the repository.

___
<a id="versionname"></a>

###  VersionName

**● VersionName**: *`string`*

*Defined in DeltaV/IVersion.ts:57*

Name of the version.
*__value__*: Name of the version.

*__remarks__*: Must be unique among version items for a given hierarchy item. This string is intended for display for a user.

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
<a id="getcomment"></a>

###  GetComment

▸ **GetComment**(): `Promise`<`string`>

*Inherited from [IDeltaVItem](l_.ideltavitem).[GetComment](l_.ideltavitem#getcomment)*

*Defined in DeltaV/IDeltaVItem.ts:34*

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

*Inherited from [IDeltaVItem](l_.ideltavitem).[GetCreatorDisplayName](l_.ideltavitem#getcreatordisplayname)*

*Defined in DeltaV/IDeltaVItem.ts:56*

Retrieves display name of the user that created this item.
*__remarks__*: Retrieves description of the creator of the file that is suitable for presentation to a user. Can be used to indicate who created that version.

*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<`string`>
String representing author name.

___
<a id="getpredecessor"></a>

###  GetPredecessor

▸ **GetPredecessor**(): `Promise`<[IVersion](l_.iversion)>

*Defined in DeltaV/IVersion.ts:43*

Previous version or null if no previous version exists.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<[IVersion](l_.iversion)>
Version item representing previous version in the list of versions or null if no previous version
exists.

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
<a id="getsuccessor"></a>

###  GetSuccessor

▸ **GetSuccessor**(): `Promise`<[IVersion](l_.iversion)>

*Defined in DeltaV/IVersion.ts:34*

Next version or null if no next version exists.
*__exception__*: NeedPrivilegesException The user doesn't have enough privileges.

*__exception__*: DavException In other cases.

**Returns:** `Promise`<[IVersion](l_.iversion)>
Version item representing next version
in the list of versions or null if no next version exists.

___
<a id="getversionableitem"></a>

###  GetVersionableItem

▸ **GetVersionableItem**(): `Promise`<[IVersionableItem](l_.iversionableitem)>

*Defined in DeltaV/IVersion.ts:49*

Hierarchy item for this version.
*__value__*: Hierarchy item for this version.

**Returns:** `Promise`<[IVersionableItem](l_.iversionableitem)>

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
<a id="setcomment"></a>

###  SetComment

▸ **SetComment**(comment: *`string`*): `Promise`<`void`>

*Inherited from [IDeltaVItem](l_.ideltavitem).[SetComment](l_.ideltavitem#setcomment)*

*Defined in DeltaV/IDeltaVItem.ts:25*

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

*Inherited from [IDeltaVItem](l_.ideltavitem).[SetCreatorDisplayName](l_.ideltavitem#setcreatordisplayname)*

*Defined in DeltaV/IDeltaVItem.ts:46*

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

