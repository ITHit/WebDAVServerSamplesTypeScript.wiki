[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Class2](ITHit.WebDAV.Server.Class2) > [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)

# Class: RefreshLockResult

Result of [ILock.refreshLock](ITHit.WebDAV.Server.Class2.ILock#refreshlock) operation.

#####

## Hierarchy

**RefreshLockResult**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Class2.RefreshLockResult#constructor)

### Properties

* [isDeep](ITHit.WebDAV.Server.Class2.RefreshLockResult#isdeep)
* [level](ITHit.WebDAV.Server.Class2.RefreshLockResult#level)
* [owner](ITHit.WebDAV.Server.Class2.RefreshLockResult#owner)
* [timeOut](ITHit.WebDAV.Server.Class2.RefreshLockResult#timeout)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new RefreshLockResult**(level: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*, isDeep: *`boolean`*, timeOut: *`Date`*, owner: *`string`*): [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)

*Defined in Class2/RefreshLockResult.d.ts:15*

**Parameters:**

| Param | Type |
| ------ | ------ |
| level | [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) |
| isDeep | `boolean` |
| timeOut | `Date` |
| owner | `string` |

**Returns:** [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)

___

## Properties

<a id="isdeep"></a>

###  isDeep

**● isDeep**: *`boolean`*

*Defined in Class2/RefreshLockResult.d.ts:26*

Indicates whether a lock is enforceable on the subtree.

#####

___
<a id="level"></a>

###  level

**● level**: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*

*Defined in Class2/RefreshLockResult.d.ts:21*

Determines whether lock is isShared.

#####

___
<a id="owner"></a>

###  owner

**● owner**: *`string`*

*Defined in Class2/RefreshLockResult.d.ts:36*

Gets/sets information about the principal taking out a lock.

#####

___
<a id="timeout"></a>

###  timeOut

**● timeOut**: *`Date`*

*Defined in Class2/RefreshLockResult.d.ts:31*

Gets/sets timeout.

#####

___

