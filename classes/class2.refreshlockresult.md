[ithit.webdav.server](../wiki) > [Class2](class2) > [RefreshLockResult](class2.refreshlockresult)

# Class: RefreshLockResult

Result of @see ILockAsync.RefreshLockAsync operation.

## Hierarchy

**RefreshLockResult**

## Index

### Constructors

* [constructor](class2.refreshlockresult#constructor)

### Properties

* [IsDeep](class2.refreshlockresult#isdeep)
* [Level](class2.refreshlockresult#level)
* [Owner](class2.refreshlockresult#owner)
* [TimeOut](class2.refreshlockresult#timeout)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new RefreshLockResult**(level: *[LockLevel](class2.locklevel)*, isDeep: *`boolean`*, timeOut: *`Date`*, owner: *`string`*): [RefreshLockResult](class2.refreshlockresult)

*Defined in Class2.module/RefreshLockResult.ts:6*

Initializes a new instance of the RefreshLockResult class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](class2.locklevel) |  Determines whether lock is shared. |
| isDeep | `boolean` |  Indicates whether a lock is enforceable on the subtree. |
| timeOut | `Date` |  Timeout value. TimeSpan.MaxValue means 'never'. |
| owner | `string` |  Principal taking out a lock. |

**Returns:** [RefreshLockResult](class2.refreshlockresult)

___

## Properties

<a id="isdeep"></a>

###  IsDeep

**● IsDeep**: *`boolean`*

*Defined in Class2.module/RefreshLockResult.ts:25*

Indicates whether a lock is enforceable on the subtree.

___
<a id="level"></a>

###  Level

**● Level**: *[LockLevel](class2.locklevel)*

*Defined in Class2.module/RefreshLockResult.ts:22*

Determines whether lock is isShared.

___
<a id="owner"></a>

###  Owner

**● Owner**: *`string`*

*Defined in Class2.module/RefreshLockResult.ts:31*

Gets/sets information about the principal taking out a lock.

___
<a id="timeout"></a>

###  TimeOut

**● TimeOut**: *`Date`*

*Defined in Class2.module/RefreshLockResult.ts:28*

Gets/sets timeout.

___

