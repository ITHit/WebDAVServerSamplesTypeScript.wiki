[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Class2](ITHit.WebDAV.Server.Class2) > [LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)

# Class: LockInfo

Serves for exchanging locking information with WebDAV engine.

#####

## Hierarchy

**LockInfo**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Class2.LockInfo#constructor)

### Properties

* [isDeep](ITHit.WebDAV.Server.Class2.LockInfo#isdeep)
* [level](ITHit.WebDAV.Server.Class2.LockInfo#level)
* [lockRoot](ITHit.WebDAV.Server.Class2.LockInfo#lockroot)
* [owner](ITHit.WebDAV.Server.Class2.LockInfo#owner)
* [timeOut](ITHit.WebDAV.Server.Class2.LockInfo#timeout)
* [token](ITHit.WebDAV.Server.Class2.LockInfo#token)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockInfo**(level: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*, isDeep: *`boolean`*, token: *`string`*, timeOut: *`any`*, owner: *`string`*, lockRoot: *`string`*): [LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)

*Defined in Class2/LockInfo.d.ts:9*

**Parameters:**

| Param | Type |
| ------ | ------ |
| level | [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) |
| isDeep | `boolean` |
| token | `string` |
| timeOut | `any` |
| owner | `string` |
| lockRoot | `string` |

**Returns:** [LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)

___

## Properties

<a id="isdeep"></a>

###  isDeep

**● isDeep**: *`boolean`*

*Defined in Class2/LockInfo.d.ts:25*

Indicates whether a lock is enforceable on the subtree.

#####

___
<a id="level"></a>

###  level

**● level**: *[LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)*

*Defined in Class2/LockInfo.d.ts:20*

Indicates whether a lock is shared or exclusive.

#####

___
<a id="lockroot"></a>

###  lockRoot

**● lockRoot**: *`string`*

*Defined in Class2/LockInfo.d.ts:42*

Parent item on which this lock is specified explicitely.

#####

___
<a id="owner"></a>

###  owner

**● owner**: *`string`*

*Defined in Class2/LockInfo.d.ts:37*

Provides information about the principal taking out a lock.

#####

___
<a id="timeout"></a>

### `<Optional>` timeOut

**● timeOut**: *`any`*

*Defined in Class2/LockInfo.d.ts:32*

Lock expiration time.

#####
*__description__*:   
Lock timeout which was requested by client. [TimeSpan.maxValue](System.TimeSpan#maxvalue) means infinity lock that never expires. The **null** value means that timeout was not provided by a client.

___
<a id="token"></a>

###  token

**● token**: *`string`*

*Defined in Class2/LockInfo.d.ts:15*

The lock token associated with a lock.

#####

___

