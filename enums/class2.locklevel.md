[ithit.webdav.server](../wiki) > [Class2](class2) > [LockLevel](class2.locklevel)

# Enumeration: LockLevel

Level of lock.
*__remarks__*: If a user sets an exclusive lock, other users will not be able to set any locks. If a user sets shared lock other users will be able to set only shared lock on the item. There could be only 1 exclusive lock set on an item or it can have 1 or more shared locks.

## Index

### Enumeration members

* [Exclusive](class2.locklevel#exclusive)
* [Shared](class2.locklevel#shared)

---

## Enumeration members

<a id="exclusive"></a>

###  Exclusive

**Exclusive**: 

*Defined in Class2.module/LockLevel.ts:13*

Exclusive lock.

___
<a id="shared"></a>

###  Shared

**Shared**: 

*Defined in Class2.module/LockLevel.ts:10*

Shared lock.

___

