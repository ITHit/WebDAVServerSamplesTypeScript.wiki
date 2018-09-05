[ithit.webdav.server](../wiki) > [Class2](class2) > [LockResult](class2.lockresult)

# Class: LockResult

Result of @see ILock.Lock operation.

## Hierarchy

**LockResult**

## Index

### Constructors

* [constructor](class2.lockresult#constructor)

### Properties

* [TimeOut](class2.lockresult#timeout)
* [Token](class2.lockresult#token)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockResult**(token: *`string`*, timeOut: *`Date`*): [LockResult](class2.lockresult)

*Defined in Class2.module/LockResult.ts:5*

Initializes a new instance of the LockResult class.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| token | `string` |  Lock token associated with a lock. |
| timeOut | `Date` |  Timeout value. TimeSpan.MaxValue means 'never'. |

**Returns:** [LockResult](class2.lockresult)

___

## Properties

<a id="timeout"></a>

###  TimeOut

**● TimeOut**: *`Date`*

*Defined in Class2.module/LockResult.ts:20*

Gets/Sets timeout value;

___
<a id="token"></a>

###  Token

**● Token**: *`string`*

*Defined in Class2.module/LockResult.ts:17*

Gets/sets lock token associated with the lock.

___

