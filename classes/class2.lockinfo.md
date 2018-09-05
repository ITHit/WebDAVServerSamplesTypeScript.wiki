[ithit.webdav.server](../wiki) > [Class2](class2) > [LockInfo](class2.lockinfo)

# Class: LockInfo

Serves for exchanging locking information with WebDAV engine.

## Hierarchy

**LockInfo**

## Index

### Constructors

* [constructor](class2.lockinfo#constructor)

### Properties

* [IsDeep](class2.lockinfo#isdeep)
* [Level](class2.lockinfo#level)
* [LockRoot](class2.lockinfo#lockroot)
* [Owner](class2.lockinfo#owner)
* [TimeOut](class2.lockinfo#timeout)
* [Token](class2.lockinfo#token)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockInfo**(level: *[LockLevel](class2.locklevel)*, isDeep: *`boolean`*, token: *`string`*, timeOut: *`Date`*, owner: *`string`*, lockRoot: *`string`*): [LockInfo](class2.lockinfo)

*Defined in Class2.module/LockInfo.ts:4*

Initializes a new instance of the LockInfo class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](class2.locklevel) |  Shared or exclusive. |
| isDeep | `boolean` |  Whether the lock is deep. |
| token | `string` |  Lock token. |
| timeOut | `Date` |  Lock timeout. |
| owner | `string` |  Lock owner. |
| lockRoot | `string` |  Parent item on which this lock is specified explicitely. |

**Returns:** [LockInfo](class2.lockinfo)

___

## Properties

<a id="isdeep"></a>

###  IsDeep

**● IsDeep**: *`boolean`*

*Defined in Class2.module/LockInfo.ts:31*

Indicates whether a lock is enforceable on the subtree.

___
<a id="level"></a>

###  Level

**● Level**: *[LockLevel](class2.locklevel)*

*Defined in Class2.module/LockInfo.ts:28*

Indicates whether a lock is shared or exclusive.

___
<a id="lockroot"></a>

###  LockRoot

**● LockRoot**: *`string`*

*Defined in Class2.module/LockInfo.ts:44*

Parent item on which this lock is specified explicitely.

___
<a id="owner"></a>

###  Owner

**● Owner**: *`string`*

*Defined in Class2.module/LockInfo.ts:41*

Provides information about the principal taking out a lock.

___
<a id="timeout"></a>

###  TimeOut

**● TimeOut**: * `Date` &#124; `null`
*

*Defined in Class2.module/LockInfo.ts:38*

Lock expiration time.
*__remarks__*: Lock timeout which was requested by client. {@link TimeSpan.MaxValue} means infinity lock that never expires. The null value means that timeout was not provided by a client.

___
<a id="token"></a>

###  Token

**● Token**: *`string`*

*Defined in Class2.module/LockInfo.ts:25*

The lock token associated with a lock.

___

