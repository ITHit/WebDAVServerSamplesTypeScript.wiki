[ithit.webdav.server](../wiki) > [L:](l_) > [LockInfo](l_.lockinfo)

# Class: LockInfo

Serves for exchanging locking information with WebDAV engine.

## Hierarchy

**LockInfo**

## Index

### Constructors

* [constructor](l_.lockinfo#constructor)

### Properties

* [IsDeep](l_.lockinfo#isdeep)
* [Level](l_.lockinfo#level)
* [LockRoot](l_.lockinfo#lockroot)
* [Owner](l_.lockinfo#owner)
* [TimeOut](l_.lockinfo#timeout)
* [Token](l_.lockinfo#token)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockInfo**(level: *[LockLevel](l_.locklevel)*, isDeep: *`boolean`*, token: *`string`*, timeOut: *`Date`*, owner: *`string`*, lockRoot: *`string`*): [LockInfo](l_.lockinfo)

*Defined in Class2/LockInfo.ts:4*

Initializes a new instance of the LockInfo class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| level | [LockLevel](l_.locklevel) |  Shared or exclusive. |
| isDeep | `boolean` |  Whether the lock is deep. |
| token | `string` |  Lock token. |
| timeOut | `Date` |  Lock timeout. |
| owner | `string` |  Lock owner. |
| lockRoot | `string` |  Parent item on which this lock is specified explicitely. |

**Returns:** [LockInfo](l_.lockinfo)

___

## Properties

<a id="isdeep"></a>

###  IsDeep

**● IsDeep**: *`boolean`*

*Defined in Class2/LockInfo.ts:31*

Indicates whether a lock is enforceable on the subtree.

___
<a id="level"></a>

###  Level

**● Level**: *[LockLevel](l_.locklevel)*

*Defined in Class2/LockInfo.ts:28*

Indicates whether a lock is shared or exclusive.

___
<a id="lockroot"></a>

###  LockRoot

**● LockRoot**: *`string`*

*Defined in Class2/LockInfo.ts:44*

Parent item on which this lock is specified explicitely.

___
<a id="owner"></a>

###  Owner

**● Owner**: *`string`*

*Defined in Class2/LockInfo.ts:41*

Provides information about the principal taking out a lock.

___
<a id="timeout"></a>

###  TimeOut

**● TimeOut**: * `Date` &#124; `null`
*

*Defined in Class2/LockInfo.ts:38*

Lock expiration time.
*__remarks__*: Lock timeout which was requested by client. {@link TimeSpan.MaxValue} means infinity lock that never expires. The null value means that timeout was not provided by a client.

___
<a id="token"></a>

###  Token

**● Token**: *`string`*

*Defined in Class2/LockInfo.ts:25*

The lock token associated with a lock.

___

