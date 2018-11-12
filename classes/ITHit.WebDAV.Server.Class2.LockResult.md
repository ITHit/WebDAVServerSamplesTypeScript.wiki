[ithit.webdav.server](Home) > [Class2](ITHit.WebDAV.Server.Class2) > [LockResult](ITHit.WebDAV.Server.Class2.LockResult)

# Class: LockResult


Result of [ILock.lock](ITHit.WebDAV.Server.Class2.ILock#lock) operation.

## Hierarchy

**LockResult**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Class2.LockResult#constructor)

### Properties

* [timeOut](ITHit.WebDAV.Server.Class2.LockResult#timeout)
* [token](ITHit.WebDAV.Server.Class2.LockResult#token)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockResult**(token: *`string`*, timeOut: *`number`*): [LockResult](ITHit.WebDAV.Server.Class2.LockResult)

*Defined in Class2/LockResult.ts:14*


Initializes a new instance of the LockResult class.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| token | `string` |  Lock token associated with a lock. |
| timeOut | `number` |  Timeout value. TimeSpan.MaxValue means 'never'. |

**Returns:** [LockResult](ITHit.WebDAV.Server.Class2.LockResult)

___

## Properties

<a id="timeout"></a>

###  timeOut

**● timeOut**: *`number`*

*Defined in Class2/LockResult.ts:14*


Gets/Sets timeout value


___
<a id="token"></a>

###  token

**● token**: *`string`*

*Defined in Class2/LockResult.ts:9*


Gets/sets lock token associated with the lock.


___

