[ithit.webdav.server](../wiki) > [DavHierarchyItem](davhierarchyitem)

# Class: DavHierarchyItem

Base class for WebDAV items (folders, files, etc).

## Hierarchy

**DavHierarchyItem**

↳  [DavFolder](davfolder)

↳  [DavFile](davfile)

## Implements

* [IHierarchyItem](ihierarchyitem)
* [ILock](class2.ilock)

## Index

### Properties

* [Path](davhierarchyitem#path)
* [context](davhierarchyitem#context)
* [fileSystemInfo](davhierarchyitem#filesysteminfo)
* [propertyValues](davhierarchyitem#propertyvalues)

### Accessors

* [Created](davhierarchyitem#created)
* [FullPath](davhierarchyitem#fullpath)
* [Modified](davhierarchyitem#modified)
* [Name](davhierarchyitem#name)

### Methods

* [CopyTo](davhierarchyitem#copyto)
* [Delete](davhierarchyitem#delete)
* [GetActiveLocks](davhierarchyitem#getactivelocks)
* [GetFileAttributes](davhierarchyitem#getfileattributes)
* [GetProperties](davhierarchyitem#getproperties)
* [GetPropertyNames](davhierarchyitem#getpropertynames)
* [Lock](davhierarchyitem#lock)
* [MoveTo](davhierarchyitem#moveto)
* [RefreshLock](davhierarchyitem#refreshlock)
* [RequireHasToken](davhierarchyitem#requirehastoken)
* [RequireUnlocked](davhierarchyitem#requireunlocked)
* [SetFileAttributes](davhierarchyitem#setfileattributes)
* [Unlock](davhierarchyitem#unlock)
* [UpdateProperties](davhierarchyitem#updateproperties)

---

## Properties

<a id="path"></a>

###  Path

**● Path**: *`string`*

*Implementation of [IHierarchyItem](ihierarchyitem).[Path](ihierarchyitem#path)*

*Defined in DavHierarchyItem.ts:48*

Gets path of the item where each part between slashes is encoded.

___
<a id="context"></a>

###  context

**● context**: *[DavContext](davcontext)*

*Defined in DavHierarchyItem.ts:57*

WebDAV Context.

___
<a id="filesysteminfo"></a>

###  fileSystemInfo

**● fileSystemInfo**: *`Stats`*

*Defined in DavHierarchyItem.ts:27*

Corresponding file or folder in the file system.

___
<a id="propertyvalues"></a>

###  propertyValues

**● propertyValues**: *[PropertyValue](propertyvalue)[]*

*Defined in DavHierarchyItem.ts:60*

User defined property values.

___

## Accessors

<a id="created"></a>

###  Created

getCreated(): `Date`

*Defined in DavHierarchyItem.ts:38*

Gets date when the item was created in UTC.

**Returns:** `Date`

___
<a id="fullpath"></a>

###  FullPath

getFullPath(): `string`

*Defined in DavHierarchyItem.ts:51*

Gets full path for this file/folder in the file system.

**Returns:** `string`

___
<a id="modified"></a>

###  Modified

getModified(): `Date`

*Defined in DavHierarchyItem.ts:43*

Gets date when the item was last modified in UTC.

**Returns:** `Date`

___
<a id="name"></a>

###  Name

getName(): `string`

*Defined in DavHierarchyItem.ts:33*

Gets name of the item.

**Returns:** `string`

___

## Methods

<a id="copyto"></a>

###  CopyTo

▸ **CopyTo**(destFolder: *[IItemCollection](iitemcollection)*, destName: *`string`*, deep: *`boolean`*, multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IHierarchyItem](ihierarchyitem).[CopyTo](ihierarchyitem#copyto)*

*Defined in DavHierarchyItem.ts:82*

Creates a copy of this item with a new name in the destination folder.
*__see__*: MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException) .

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| deep | `boolean` |  Indicates whether to copy entire subtree. |
| multistatus | [MultistatusException](multistatusexception) |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using |

**Returns:** `void`

___
<a id="delete"></a>

###  Delete

▸ **Delete**(multistatus: *[MultistatusException](multistatusexception)*): `void`

*Implementation of [IHierarchyItem](ihierarchyitem).[Delete](ihierarchyitem#delete)*

*Defined in DavHierarchyItem.ts:100*

Deletes this item.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| multistatus | [MultistatusException](multistatusexception) |  If some items fail to delete but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException)}. |

**Returns:** `void`

___
<a id="getactivelocks"></a>

###  GetActiveLocks

▸ **GetActiveLocks**(): `IEnumerable`<[LockInfo](class2.lockinfo)>

*Implementation of [ILock](class2.ilock).[GetActiveLocks](class2.ilock#getactivelocks)*

*Defined in DavHierarchyItem.ts:178*

Retrieves non expired locks for this item.

**Returns:** `IEnumerable`<[LockInfo](class2.lockinfo)>
Enumerable with information about locks.

___
<a id="getfileattributes"></a>

###  GetFileAttributes

▸ **GetFileAttributes**(value: *`any`*): `void`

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

*Implementation of [IHierarchyItem](ihierarchyitem).[GetProperties](ihierarchyitem#getproperties)*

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

*Implementation of [IHierarchyItem](ihierarchyitem).[GetPropertyNames](ihierarchyitem#getpropertynames)*

*Defined in DavHierarchyItem.ts:128*

Retrieves names of all user defined properties.

**Returns:** `IEnumerable`<[PropertyName](propertyname)>
Property names.

___
<a id="lock"></a>

###  Lock

▸ **Lock**(level: *[LockLevel](class2.locklevel)*, isDeep: *`boolean`*, requestedTimeOut: *`Date`*, owner: *`string`*): `void`

*Implementation of [ILock](class2.ilock).[Lock](class2.ilock#lock)*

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

*Implementation of [IHierarchyItem](ihierarchyitem).[MoveTo](ihierarchyitem#moveto)*

*Defined in DavHierarchyItem.ts:92*

Moves this item to the destination folder under a new name.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| destFolder | [IItemCollection](iitemcollection) |  Destination folder. |
| destName | `string` |  Name of the destination item. |
| multistatus | [MultistatusException](multistatusexception) |  If some items fail to copy but operation in whole shall be continued, add information about the error into @paramref multistatus using {@link MultistatusException.AddInnerException(string,ITHit.WebDAV.Server.DavException)}. |

**Returns:** `void`

___
<a id="refreshlock"></a>

###  RefreshLock

▸ **RefreshLock**(token: *`string`*, requestedTimeOut: *`Date`*): `void`

*Implementation of [ILock](class2.ilock).[RefreshLock](class2.ilock#refreshlock)*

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

*Implementation of [IHierarchyItem](ihierarchyitem).[UpdateProperties](ihierarchyitem#updateproperties)*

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

