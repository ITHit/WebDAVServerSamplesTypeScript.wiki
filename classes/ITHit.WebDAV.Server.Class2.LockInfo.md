[ithit.webdav.server](Home) > [Class2](ITHit.WebDAV.Server.Class2) > [LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)

# Class: LockInfo


Serves for exchanging locking information with WebDAV engine.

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

⊕ **new LockInfo**(level?: * [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) &#124; `null`*, isDeep?: * `boolean` &#124; `null`*, token?: * `string` &#124; `null`*, timeOut?: * `number` &#124; `null`*, owner?: * `string` &#124; `null`*, lockRoot?: * `string` &#124; `null`*): [LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)

*Defined in Class2/LockInfo.ts:38*


Initializes a new instance of the LockInfo class.


**Parameters:**

| Name | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `Default value` level |  [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) &#124; `null`|  null |  Shared or exclusive. |
| `Default value` isDeep |  `boolean` &#124; `null`|  null |  Whether the lock is deep. |
| `Default value` token |  `string` &#124; `null`|  null |  Lock token. |
| `Default value` timeOut |  `number` &#124; `null`|  null |  Lock timeout. |
| `Default value` owner |  `string` &#124; `null`|  null |  Lock owner. |
| `Default value` lockRoot |  `string` &#124; `null`|  null |  Parent item on which this lock is specified explicitely. |

**Returns:** [LockInfo](ITHit.WebDAV.Server.Class2.LockInfo)

___

## Properties

<a id="isdeep"></a>

###  isDeep

**● isDeep**: * `boolean` &#124; `null`
*

*Defined in Class2/LockInfo.ts:21*


Indicates whether a lock is enforceable on the subtree.


___
<a id="level"></a>

###  level

**● level**: * [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel) &#124; `null`
*

*Defined in Class2/LockInfo.ts:16*


Indicates whether a lock is shared or exclusive.


___
<a id="lockroot"></a>

###  lockRoot

**● lockRoot**: * `string` &#124; `null`
*

*Defined in Class2/LockInfo.ts:38*


Parent item on which this lock is specified explicitely


___
<a id="owner"></a>

###  owner

**● owner**: * `string` &#124; `null`
*

*Defined in Class2/LockInfo.ts:33*


Provides information about the principal taking out a lock.


___
<a id="timeout"></a>

###  timeOut

**● timeOut**: * `number` &#124; `null`
*

*Defined in Class2/LockInfo.ts:28*


Lock expiration time.



 *__remarks__*: 

Lock timeout which was requested by client. {@link TimeSpan.MaxValue} means infinity lock that never expires. The null value means that timeout was not provided by a client.
 



___
<a id="token"></a>

###  token

**● token**: * `string` &#124; `null`
*

*Defined in Class2/LockInfo.ts:11*


The lock token associated with a lock.


___

