[ithit.webdav.server](Home) > [Class2](ITHit.WebDAV.Server.Class2) > [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)

# Class: RefreshLockResult


Result of [ILock.refreshLock](ITHit.WebDAV.Server.Class2.ILock#refreshlock) operation.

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

⊕ **new RefreshLockResult**(level: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*, isDeep: *`boolean`*, timeOut: *`number`*, owner: *`string`*): [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)

*Defined in Class2/RefreshLockResult.ts:26*


Initializes a new instance of the RefreshLockResult class.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) |  Determines whether lock is shared. |
| isDeep | `boolean` |  Indicates whether a lock is enforceable on the subtree. |
| timeOut | `number` |  Timeout value. TimeSpan.MaxValue means 'never'. |
| owner | `string` |  Principal taking out a lock. |

**Returns:** [RefreshLockResult](ITHit.WebDAV.Server.Class2.RefreshLockResult)

___

## Properties

<a id="isdeep"></a>

###  isDeep

**● isDeep**: *`boolean`*

*Defined in Class2/RefreshLockResult.ts:16*


Indicates whether a lock is enforceable on the subtree.


___
<a id="level"></a>

###  level

**● level**: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*

*Defined in Class2/RefreshLockResult.ts:11*


Determines whether lock is isShared.


___
<a id="owner"></a>

###  owner

**● owner**: *`string`*

*Defined in Class2/RefreshLockResult.ts:26*


Gets/sets information about the principal taking out a lock.


___
<a id="timeout"></a>

###  timeOut

**● timeOut**: *`number`*

*Defined in Class2/RefreshLockResult.ts:21*


Gets/sets timeout.


___

