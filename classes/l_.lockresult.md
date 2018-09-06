[ithit.webdav.server](../wiki) > [L:](l_) > [LockResult](l_.lockresult)

# Class: LockResult

Result of @see ILock.Lock operation.

## Hierarchy

**LockResult**

## Index

### Constructors

* [constructor](l_.lockresult#constructor)

### Properties

* [TimeOut](l_.lockresult#timeout)
* [Token](l_.lockresult#token)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockResult**(token: *`string`*, timeOut: *`Date`*): [LockResult](l_.lockresult)

*Defined in Class2/LockResult.ts:5*

Initializes a new instance of the LockResult class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| token | `string` |  Lock token associated with a lock. |
| timeOut | `Date` |  Timeout value. TimeSpan.MaxValue means 'never'. |

**Returns:** [LockResult](l_.lockresult)

___

## Properties

<a id="timeout"></a>

###  TimeOut

**● TimeOut**: *`Date`*

*Defined in Class2/LockResult.ts:20*

Gets/Sets timeout value;

___
<a id="token"></a>

###  Token

**● Token**: *`string`*

*Defined in Class2/LockResult.ts:17*

Gets/sets lock token associated with the lock.

___

