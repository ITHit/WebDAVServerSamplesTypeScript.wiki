[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Class2](ITHit.WebDAV.Server.Class2) > [ILock](ITHit.WebDAV.Server.Class2.ILock)

# Interface: ILock

Defines the properties and methods that WebDAV Class 2 compliant server hierarchy items must implement.

#####
*__remarks__*:   

This interface provides the means for locking the hierarchy item, updating lock timeout and accessing the list of applied locks. To create WebDAV Class 2 compliant server you must implement this interface on your file and folder items.

When this interface is implemented on an item the server reports Class 2 compliance, returning DAV: 1, 2, 3 header in response to the OPTIONS request. Note that while most WebDAV clients never lock folder items, you must still add this interface on folders, as soon as WebDAV clients submit OPTIONS request against folder items when discovering server compliance.

When a WebDAV client requires to protect an item from concurrent updates, it locks the item (usually file), submitting lock request to server. The server generates the new lock-token, marks the item as locked and returns the new lock-token to the client. The WebDAV client application keeps the lock-token and when it requires to perform any updates, it supplies the lock-token with the request. When the server receives the update request, it verifies that the lock token belongs to the item that is being updated and performs modifications.

## Hierarchy

**ILock**

## Index

### Methods

* [getActiveLocks](ITHit.WebDAV.Server.Class2.ILock#getactivelocks)
* [lock](ITHit.WebDAV.Server.Class2.ILock#lock)
* [refreshLock](ITHit.WebDAV.Server.Class2.ILock#refreshlock)
* [unlock](ITHit.WebDAV.Server.Class2.ILock#unlock)

---

## Methods

<a id="getactivelocks"></a>

###  getActiveLocks

▸ **getActiveLocks**(): `Promise`<`IEnumerable`<[LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)>>

*Defined in Class2/ILock.d.ts:46*

Gets the [IEnumerable`1](System.Collections.Generic.IEnumerable%601) with all locks for this item.

#####
*__remarks__*:   
 This property must return all locks for the item including deep locks on any of the parent folders.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Returns:** `Promise`<`IEnumerable`<[LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)>>
.

___
<a id="lock"></a>

###  lock

▸ **lock**(level: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*, isDeep: *`boolean`*, requestedTimeOut: *`Date`*, owner: *`string`*): `Promise`<[LockResult](ITHit.WebDAV.Server.Class2.LockResult)>

*Defined in Class2/ILock.d.ts:67*

Locks this item.

#####
*__remarks__*:   
This method is called when item is being locked by WebDAV client. In your implementation you must do the following:  
1.Generate the new lock-token, usually GUID.  
  
2.Save information about the lock in a storage.  
  
3.Associate the lock with the item in the repository.  
  
4.Return the lock-token to the Engine.  
Optionally in in this method you can modify the lock timeout requested by client. For example instead of infinity lock you can set lock for some limited time. You must return both lock-token and lock timeout via [LockResult](ITHit.WebDAV.Server.Class2.LockResult) return value, the engine than sends the lock-token and timeout values back to WebDAV client.

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This folder was locked. Client did not provide the lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) Errors has occured during processing of the subtree.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) |  Whether lock is shared or exclusive. If an exclusive lock is set other users are not be able to set any locks. If a shared lock is set other users are able to set shared lock on the item. |
| isDeep | `boolean` |  Specifies if the lock applied only to this item or to the entire subtree. |
| requestedTimeOut | `Date` |  Lock timeout which was requested by client. [maxValue](System.TimeSpan#maxvalue) means infinity lock that never expires. Note that your server can ignore this parameter and set timeout that is different from the one requested by client. Some clients may not provide any timeout. The <b>null</b> is passed in this case. |
| owner | `string` |  Owner of the lock as specified by client. |

**Returns:** `Promise`<[LockResult](ITHit.WebDAV.Server.Class2.LockResult)>
Instance of [LockResult](ITHit.WebDAV.Server.Class2.LockResult)  that contains lock-token and timeout that was actually set.

___
<a id="refreshlock"></a>

###  refreshLock

▸ **refreshLock**(token: *`string`*, requestedTimeOut: *`Date`*): `Promise`<[RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)>

*Defined in Class2/ILock.d.ts:84*

Updates lock timeout information on this item.

#####
*__remarks__*:   
This method is called when WebDAV client wants to modify (usually prolong) timeout for the previously set lock. In this method implementation you can update the lock timeout. Note that you can ignore the requested timout and set timeout that is different from the one requested by client.

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This folder was locked. Client did not provide the lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) Errors has occurred during processing of the subtree.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| token | `string` |  Lock token. |
| requestedTimeOut | `Date` |  Lock timeout which was requested by client. [maxValue](System.TimeSpan#maxvalue) means infinity lock that never expires. Note that your server can ignore this parameter and set timeout that is different from the one requested by client. |

**Returns:** `Promise`<[RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)>
Instance of [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)  that contains information about the lock including timeout that was actually set.

___
<a id="unlock"></a>

###  unlock

▸ **unlock**(lockToken: *`string`*): `Promise`<`void`>

*Defined in Class2/ILock.d.ts:100*

Removes lock with the specified token from this item.

#####
*__remarks__*:   

If this lock included more than one hierarchy item, the lock is removed from all items included in the lock.

*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This folder was locked. Client did not provide the lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [MultistatusException](ITHit.WebDAV.Server.MultistatusException) Errors has occured during processing of the subtree.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| lockToken | `string` |  Lock with this token should be removed from the item. |

**Returns:** `Promise`<`void`>
.

___

