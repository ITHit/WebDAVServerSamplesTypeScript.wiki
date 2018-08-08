[ithit.webdav.server](../README.md) > [IFolderAsync](../interfaces/ifolderasync.md)

# Interface: IFolderAsync

Represents a folder in the WebDAV repository.
*__remarks__*: Defines the properties and methods that WebDAV server folder objects must implement. In addition to methods and properties provided by @see IHierarchyItemAsync and @see IItemCollectionAsync this interface also provides methods for creating WebDAV items (folders and files).

## Hierarchy

↳  [IItemCollectionAsync](iitemcollectionasync.md)

**↳ IFolderAsync**

## Index

### Properties

* [Created](ifolderasync.md#created)
* [Modified](ifolderasync.md#modified)
* [Name](ifolderasync.md#name)
* [Path](ifolderasync.md#path)

### Methods

* [CopyToAsync](ifolderasync.md#copytoasync)
* [CreateFileAsync](ifolderasync.md#createfileasync)
* [CreateFolderAsync](ifolderasync.md#createfolderasync)
* [DeleteAsync](ifolderasync.md#deleteasync)
* [GetChildrenAsync](ifolderasync.md#getchildrenasync)
* [GetPropertiesAsync](ifolderasync.md#getpropertiesasync)
* [GetPropertyNamesAsync](ifolderasync.md#getpropertynamesasync)
* [MoveToAsync](ifolderasync.md#movetoasync)
* [UpdatePropertiesAsync](ifolderasync.md#updatepropertiesasync)

---

## Properties

<a id="created"></a>

###  Created

**● Created**: *`Date`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Created](ihierarchyitemasync.md#created)*

*Defined in IHierarchyItem.ts:27*

Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).

___
<a id="modified"></a>

###  Modified

**● Modified**: *`Date`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Modified](ihierarchyitemasync.md#modified)*

*Defined in IHierarchyItem.ts:34*

Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).
*__remarks__*: Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.

___
<a id="name"></a>

###  Name

**● Name**: *`string`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Name](ihierarchyitemasync.md#name)*

*Defined in IHierarchyItem.ts:22*

Gets the name of the item in repository.

___
<a id="path"></a>

###  Path

**● Path**: *`string`*

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[Path](ihierarchyitemasync.md#path)*

*Defined in IHierarchyItem.ts:172*

Unique item path in the repository relative to storage root.
*__remarks__*: The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call @see DavRequest.ApplicationPath property and attach it to url returned by @see Path property.

*__remarks__*: Every part of the path (between '/' characters) shall be encoded, for example using @see EncodeUtil .

*__remarks__*: Examples:

*   @description File: myfolder/my%20doc.docx
*   @description Folder: myfolder/folder/
*   @description History item: myfolder/mydoc.docx?history
*   @description Version: myfolder/mydoc.docx?version=5

*__property__*: String representing relative item path in the repository.

___

## Methods

<a id="copytoasync"></a>

###  CopyToAsync

▸ **CopyToAsync**(destFolder: *[IItemCollectionAsync](iitemcollectionasync.md)*, destName: *`string`*, deep: *`boolean`*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[CopyToAsync](ihierarchyitemasync.md#copytoasync)*

*Defined in IHierarchyItem.ts:59*

Creates a copy of this item with a new name in the destination folder.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

*__exception__*: {LockedException} Destination item was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {MultistatusException} Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: {DavException} In other cases. Possible status value is @see DavStatus.CONFLICT if destination folder doesn't exist.

*__remarks__*: If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error @paramref multistatus container.

*__remarks__*: A CopyToAsync method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.

**Parameters:**

| Param | Type |
| ------ | ------ |
| destFolder | [IItemCollectionAsync](iitemcollectionasync.md) |
| destName | `string` |
| deep | `boolean` |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="createfileasync"></a>

###  CreateFileAsync

▸ **CreateFileAsync**(name: *`string`*): `Promise`<[IFileAsync](ifileasync.md)>

*Defined in Class1/IFolder.ts:25*

Creates new WebDAV file with the specified name in this folder.
*__exception__*: {LockedException} This folder was locked. Client did not provide the lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {DavException} In other cases.

*__remarks__*: You must create a file in your repository during this call. After calling this method Engine calls @see IContentAsync.WriteAsync.

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |

**Returns:** `Promise`<[IFileAsync](ifileasync.md)>

___
<a id="createfolderasync"></a>

###  CreateFolderAsync

▸ **CreateFolderAsync**(name: *`string`*): `Promise`<`any`>

*Defined in Class1/IFolder.ts:36*

Creates new WebDAV folder with the specified name in this folder.
*__exception__*: {LockedException} This folder was locked. Client did not provide the lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {DavException} In other cases.

**Parameters:**

| Param | Type |
| ------ | ------ |
| name | `string` |

**Returns:** `Promise`<`any`>

___
<a id="deleteasync"></a>

###  DeleteAsync

▸ **DeleteAsync**(multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[DeleteAsync](ihierarchyitemasync.md#deleteasync)*

*Defined in IHierarchyItem.ts:95*

Deletes this item.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

*__exception__*: {LockedException} This item or its parent was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {MultistatusException} Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: {DavException} In other cases. Possible status value is @see DavStatus.CONFLICT if destination folder doesn't exist.

**Parameters:**

| Param | Type |
| ------ | ------ |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="getchildrenasync"></a>

###  GetChildrenAsync

▸ **GetChildrenAsync**(propNames: *`Array`<[PropertyName](../classes/propertyname.md)>*): `Promise`<[IHierarchyItemAsync](ihierarchyitemasync.md)>

*Inherited from [IItemCollectionAsync](iitemcollectionasync.md).[GetChildrenAsync](iitemcollectionasync.md#getchildrenasync)*

*Defined in IItemCollection.ts:19*

Gets direct children of this folder.

**Parameters:**

| Param | Type |
| ------ | ------ |
| propNames | `Array`<[PropertyName](../classes/propertyname.md)> |

**Returns:** `Promise`<[IHierarchyItemAsync](ihierarchyitemasync.md)>
@see IEnumerable{T}  with @see IHierarchyItemAsync  items. Each item is a file or folder item.

___
<a id="getpropertiesasync"></a>

###  GetPropertiesAsync

▸ **GetPropertiesAsync**(props: *`Array`<[PropertyName](../classes/propertyname.md)>*, allprop: *`boolean`*): `Promise`<[PropertyValue](../classes/propertyvalue.md)>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[GetPropertiesAsync](ihierarchyitemasync.md#getpropertiesasync)*

*Defined in IHierarchyItem.ts:107*

Gets values of all properties or selected properties for this item.
*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {DavException} In other cases.

**Parameters:**

| Param | Type |
| ------ | ------ |
| props | `Array`<[PropertyName](../classes/propertyname.md)> |
| allprop | `boolean` |

**Returns:** `Promise`<[PropertyValue](../classes/propertyvalue.md)>
Enumerable with property values.

___
<a id="getpropertynamesasync"></a>

###  GetPropertyNamesAsync

▸ **GetPropertyNamesAsync**(): `Promise`<[PropertyName](../classes/propertyname.md)>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[GetPropertyNamesAsync](ihierarchyitemasync.md#getpropertynamesasync)*

*Defined in IHierarchyItem.ts:115*

Gets names of all properties for this item.
*__remarks__*: Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.

**Returns:** `Promise`<[PropertyName](../classes/propertyname.md)>
Enumerable with available property names.

___
<a id="movetoasync"></a>

###  MoveToAsync

▸ **MoveToAsync**(destFolder: *[IItemCollectionAsync](iitemcollectionasync.md)*, destName: *`string`*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[MoveToAsync](ihierarchyitemasync.md#movetoasync)*

*Defined in IHierarchyItem.ts:79*

Moves this item to the destination folder under a new name.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

*__exception__*: {LockedException} The source or the destination item was locked and client did not provide lock token.

*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {MultistatusException} Errors has occured during processing of item in the subtree and whole operation shall be aborted.

*__exception__*: {DavException} In other cases. Possible status value is @see DavStatus.CONFLICT if destination folder doesn't exist.

*__remarks__*: If the item is locked the server must not move any locks with the item. However, items must be added to an existing lock at the destination.

**Parameters:**

| Param | Type |
| ------ | ------ |
| destFolder | [IItemCollectionAsync](iitemcollectionasync.md) |
| destName | `string` |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___
<a id="updatepropertiesasync"></a>

###  UpdatePropertiesAsync

▸ **UpdatePropertiesAsync**(setProps: *`Array`<[PropertyValue](../classes/propertyvalue.md)>*, delProps: *`Array`<[PropertyName](../classes/propertyname.md)>*, multistatus: *`Error`*): `Promise`<`any`>

*Inherited from [IHierarchyItemAsync](ihierarchyitemasync.md).[UpdatePropertiesAsync](ihierarchyitemasync.md#updatepropertiesasync)*

*Defined in IHierarchyItem.ts:153*

Adds, modifies and removes properties for this item.
*__exception__*: {NeedPrivilegesException} The user doesn't have enough privileges.

*__exception__*: {InsufficientStorageException} Quota limit is reached.

*__exception__*: {LockedException} This item was locked and client did not provide lock token.

*__exception__*: {MultistatusException} The exception shall contain statuses for all properties that failed to update. Typical property error statuses:

*   @see DavStatus.CONFLICT - the client has provided a value whose semantics are not appropriate for the property, this includes trying to set read-only properties.
*   @see DavStatus.FAILED_DEPENDENCY - indicates this action would have succeeded if it were not for the conflict with updating/removing some other property.

*__exception__*: {DavException} In other cases.

*__remarks__*: In your @see UpdatePropertiesAsync implementation you will create, modify and delete item properties. Single property update request may invoke following methods of single item which update properties:

*   @see IAclHierarchyItemAsync.SetOwnerAsync(IPrincipalAsync)
*   @see IAclHierarchyItemAsync.SetGroupAsync(IPrincipalAsync)
*   @see IVersionableItemAsync.SetAutoVersionAsync(AutoVersion)
*   @see IDeltaVItemAsync.SetCommentAsync(string)
*   @see IDeltaVItemAsync.SetCreatorDisplayNameAsync(string)
*   @see IPrincipalAsync.SetGroupMembersAsync(IList{IPrincipalAsync})
*   @see IHierarchyItemAsync.UpdatePropertiesAsync(IList{PropertyValue}, IList{PropertyName}, MultistatusException) Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status @see DavStatus.FAILED_DEPENDENCY

*__remarks__*: The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in @see DavContextBaseAsync.BeforeResponseAsync .

**Parameters:**

| Param | Type |
| ------ | ------ |
| setProps | `Array`<[PropertyValue](../classes/propertyvalue.md)> |
| delProps | `Array`<[PropertyName](../classes/propertyname.md)> |
| multistatus | `Error` |

**Returns:** `Promise`<`any`>

___

