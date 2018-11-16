[ithit.webdav.server](Home) > [Class1](ITHit.WebDAV.Server.Class1) > [IFolder](ITHit.WebDAV.Server.Class1.IFolder)

# Interface: IFolder


Represents a folder in the WebDAV repository.



 *__remarks__*: 

Defines the properties and methods that WebDAV server folder objects must implement. In addition to methods and properties provided by [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) and [IItemCollection](ITHit.WebDAV.Server.IItemCollection) this interface also provides methods for creating WebDAV items (folders and files).
 


## Hierarchy

↳  [IItemCollection](ITHit.WebDAV.Server.IItemCollection)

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

*Defined in IHierarchyItem.ts:33*


Gets the creation date of the item in repository expressed as the coordinated universal time (UTC).


___
<a id="modified"></a>

###  modified

**● modified**: *`Date`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[modified](ITHit.WebDAV.Server.IHierarchyItem#modified)*

*Defined in IHierarchyItem.ts:40*


Gets the last modification date of the item in repository expressed as the coordinated universal time (UTC).



 *__remarks__*: 

Value of this property must change only when content of the item changes. It must not change when item is locked or unlocked or properties modified. In particular Mac OS relies on such behavior.
 



___
<a id="name"></a>

###  name

**● name**: *`string`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[name](ITHit.WebDAV.Server.IHierarchyItem#name)*

*Defined in IHierarchyItem.ts:28*


Gets the name of the item in repository.


___
<a id="path"></a>

###  path

**● path**: *`string`*

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[path](ITHit.WebDAV.Server.IHierarchyItem#path)*

*Defined in IHierarchyItem.ts:52*


Unique item path in the repository relative to storage root.



 *__remarks__*: 

The URL returned by this property is relative to storage root. If your server root is located at [http://example.webdavsystem.com:8080/myserver/](http://example.webdavsystem.com:8080/myserver/) and the item URL is [http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc](http://example.webdavsystem.com:8080/myserver/myfolder/myitem.doc) this property implementation must return myfolder/myitem.doc. To calculate the entire item URL the engine will call [DavRequest.applicationPath](ITHit.WebDAV.Server.Extensibility.DavRequest#applicationpath) property and attach it to url returned by [path](ITHit.WebDAV.Server.Class1.IFolder#path) property.

Every part of the path (between '/' characters) shall be encoded,
 



___

## Methods

<a id="copyto"></a>

###  copyTo

▸ **copyTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[copyTo](ITHit.WebDAV.Server.IHierarchyItem#copyto)*

*Defined in IHierarchyItem.ts:78*


Creates a copy of this item with a new name in the destination folder.


 
 *__exception__*: LockedException Destination item was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.
 


 
 *__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) if destination folder doesn't exist.
 



 *__remarks__*: 

If error occurred while copying file located in a subtree, the server should try to continue copy operation and copy all other items. In this case you must add that error multistatus container.

A CopyTo method invocation must not copy any locks active on the source item. However, if this method copies the item into a folder that has a deep lock, then the destination item must be added to the lock.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](ITHit.WebDAV.Server.IItemCollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  If some items fail to copy but operation in whole shall be continued, add information about the error into multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception). |

**Returns:** `void`

___
<a id="createfile"></a>

###  createFile

▸ **createFile**(name: *`string`*): `Promise`< [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) &#124; `null`>

*Defined in Class1/IFolder.ts:26*


Creates new WebDAV file with the specified name in this folder.


 
 *__exception__*: LockedException This folder was locked. Client did not provide the lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: DavException In other cases.
 



 *__remarks__*: 

You must create a file in your repository during this call. After calling this method Engine calls [IContent.write](ITHit.WebDAV.Server.IContent#write).
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Name of the file to create. |

**Returns:** `Promise`< [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) &#124; `null`>

___
<a id="createfolder"></a>

###  createFolder

▸ **createFolder**(name: *`string`*): `void`

*Defined in Class1/IFolder.ts:37*


Creates new WebDAV folder with the specified name in this folder.


 
 *__exception__*: LockedException This folder was locked. Client did not provide the lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: DavException In other cases.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| name | `string` |  Name of the folder to create. |

**Returns:** `void`

___
<a id="delete"></a>

###  delete

▸ **delete**(multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `Promise`<`void`>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[delete](ITHit.WebDAV.Server.IHierarchyItem#delete)*

*Defined in IHierarchyItem.ts:114*


Deletes this item.


 
 *__exception__*: LockedException This item or its parent was locked and client did not provide lock token.
 


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: InsufficientStorageException Quota limit is reached.
 


 
 *__exception__*: MultistatusException Errors has occured during processing of item in the subtree and whole operation shall be aborted.
 


 
 *__exception__*: DavException In other cases. Possible status value is [DavStatus.CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict) if destination folder doesn't exist.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  If some items fail to delete but operation in whole shall be continued, add information about the error into multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception). |

**Returns:** `Promise`<`void`>

___
<a id="getchildren"></a>

###  getChildren

▸ **getChildren**(propNames: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*): `Promise`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)[]>

*Inherited from [IItemCollection](ITHit.WebDAV.Server.IItemCollection).[getChildren](ITHit.WebDAV.Server.IItemCollection#getchildren)*

*Defined in IItemCollection.ts:20*


Gets direct children of this folder.



 *__remarks__*: 

In this method implementation, you must create and return the list of files and folders contained in this folder. Often in this method you will also verify user permissions and return only items that the user has rights to see.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| propNames | [PropertyName](ITHit.WebDAV.Server.PropertyName)[] |  List of properties requested by the client. |

**Returns:** `Promise`<[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)[]>

___
<a id="getproperties"></a>

###  getProperties

▸ **getProperties**(props: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*, allprop: *`boolean`*): `Promise`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getProperties](ITHit.WebDAV.Server.IHierarchyItem#getproperties)*

*Defined in IHierarchyItem.ts:125*


Gets values of all properties or selected properties for this item. If a property does not exist for this hierarchy item then the property value shall not be returned.


 
 *__exception__*: NeedPrivilegesException The user doesn't have enough privileges.
 


 
 *__exception__*: DavException In other cases.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| props | [PropertyName](ITHit.WebDAV.Server.PropertyName)[] |
| allprop | `boolean` |  If it is true it means that besides properties listed in props you need to return all properties you think may be useful to client. |

**Returns:** `Promise`<[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]>
Enumerable with property values.

___
<a id="getpropertynames"></a>

###  getPropertyNames

▸ **getPropertyNames**(): `Promise`<[PropertyName](ITHit.WebDAV.Server.PropertyName)[]>

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[getPropertyNames](ITHit.WebDAV.Server.IHierarchyItem#getpropertynames)*

*Defined in IHierarchyItem.ts:133*


Gets names of all properties for this item.



 *__remarks__*: 

Most WebDAV clients never request list of property names, so your implementation can just return empty enumerable.
 



**Returns:** `Promise`<[PropertyName](ITHit.WebDAV.Server.PropertyName)[]>
Enumerable with available property names.

___
<a id="moveto"></a>

###  moveTo

▸ **moveTo**(destFolder: *[IItemCollection](ITHit.WebDAV.Server.IItemCollection)*, destName: *`string`*, multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[moveTo](ITHit.WebDAV.Server.IHierarchyItem#moveto)*

*Defined in IHierarchyItem.ts:98*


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
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  If some items fail to copy but operation in whole shall be continued, add information about the error into multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception). |

**Returns:** `void`

___
<a id="updateproperties"></a>

###  updateProperties

▸ **updateProperties**(setProps: *[PropertyValue](ITHit.WebDAV.Server.PropertyValue)[]*, delProps: *[PropertyName](ITHit.WebDAV.Server.PropertyName)[]*, multistatus: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `void`

*Inherited from [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem).[updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties)*

*Defined in IHierarchyItem.ts:168*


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

*   [IHierarchyItem.updateProperties](ITHit.WebDAV.Server.IHierarchyItem#updateproperties) Engine will update properties (call these methods) one by one unless exception is thrown. If an exception is thrown during a property update engine will report all remaining properties as failed with status [DavStatus.FAILED\_DEPENDENCY](ITHit.WebDAV.Server.DavStatus#failed_dependency)

The standard requires that request which updates properties is atomic (PROPPATCH). If your storage supports transactions then atomicity requirement can be implemented by committing or rollbacking the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse).
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| setProps | [PropertyValue](ITHit.WebDAV.Server.PropertyValue)[] |  List of properties to be set. |
| delProps | [PropertyName](ITHit.WebDAV.Server.PropertyName)[] |  List of property names to be removed. Properties that don't exist shall be skipped. |
| multistatus | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  The standard requires this operation to be transactional. If some properties fail to update but there is no possibility to rollback the transaction in [DavContextBase.beforeResponse](ITHit.WebDAV.Server.DavContextBase#beforeresponse) , add information about the error into multistatus using [MultistatusException.addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception). In this case engine will report correct statuses for all properties at least (although this is against standard). |

**Returns:** `void`

___

