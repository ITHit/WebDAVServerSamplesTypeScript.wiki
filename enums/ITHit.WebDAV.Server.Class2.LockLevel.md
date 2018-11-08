[ithit.webdav.server](Home) > [Class2](ITHit.WebDAV.Server.Class2) > [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)

# Enumeration: LockLevel


Level of lock.



 *__remarks__*: 

If a user sets an exclusive lock, other users will not be able to set any locks. If a user sets shared lock other users will be able to set only shared lock on the item. There could be only 1 exclusive lock set on an item or it can have 1 or more shared locks.
 


## Index

### Enumeration members

* [exclusive](ITHit.WebDAV.Server.Class2.LockLevel#exclusive)
* [shared](ITHit.WebDAV.Server.Class2.LockLevel#shared)

---

## Enumeration members

<a id="exclusive"></a>

###  exclusive

**exclusive**: 

*Defined in Class2/LockLevel.ts:17*


Exclusive lock.


___
<a id="shared"></a>

###  shared

**shared**: 

*Defined in Class2/LockLevel.ts:12*


Shared lock.


___

