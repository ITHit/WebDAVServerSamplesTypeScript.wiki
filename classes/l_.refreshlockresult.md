[ithit.webdav.server](../wiki) > [L:](l_) > [RefreshLockResult](l_.refreshlockresult)

# Class: RefreshLockResult

Result of @see ILockAsync.RefreshLockAsync operation.

## Hierarchy

**RefreshLockResult**

## Index

### Constructors

* [constructor](l_.refreshlockresult#constructor)

### Properties

* [IsDeep](l_.refreshlockresult#isdeep)
* [Level](l_.refreshlockresult#level)
* [Owner](l_.refreshlockresult#owner)
* [TimeOut](l_.refreshlockresult#timeout)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new RefreshLockResult**(level: *[LockLevel](l_.locklevel)*, isDeep: *`boolean`*, timeOut: *`Date`*, owner: *`string`*): [RefreshLockResult](l_.refreshlockresult)

*Defined in Class2/RefreshLockResult.ts:6*

Initializes a new instance of the RefreshLockResult class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](l_.locklevel) |  Determines whether lock is shared. |
| isDeep | `boolean` |  Indicates whether a lock is enforceable on the subtree. |
| timeOut | `Date` |  Timeout value. TimeSpan.MaxValue means 'never'. |
| owner | `string` |  Principal taking out a lock. |

**Returns:** [RefreshLockResult](l_.refreshlockresult)

___

## Properties

<a id="isdeep"></a>

###  IsDeep

**● IsDeep**: *`boolean`*

*Defined in Class2/RefreshLockResult.ts:25*

Indicates whether a lock is enforceable on the subtree.

___
<a id="level"></a>

###  Level

**● Level**: *[LockLevel](l_.locklevel)*

*Defined in Class2/RefreshLockResult.ts:22*

Determines whether lock is isShared.

___
<a id="owner"></a>

###  Owner

**● Owner**: *`string`*

*Defined in Class2/RefreshLockResult.ts:31*

Gets/sets information about the principal taking out a lock.

___
<a id="timeout"></a>

###  TimeOut

**● TimeOut**: *`Date`*

*Defined in Class2/RefreshLockResult.ts:28*

Gets/sets timeout.

___

