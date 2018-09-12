[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Class2](ITHit.WebDAV.Server.Class2) > [LockLevel](ITHit.WebDAV.Server.Class2.LockLevel)

# Enumeration: LockLevel

Level of lock.

#####
*__description__*:   
If a user sets an exclusive lock, other users will not be able to set any locks. If a user sets shared lock other users will be able to set only shared lock on the item. There could be only 1 exclusive lock set on an item or it can have 1 or more shared locks.

## Index

### Enumeration members

* [Exclusive](ITHit.WebDAV.Server.Class2.LockLevel#exclusive)
* [Shared](ITHit.WebDAV.Server.Class2.LockLevel#shared)

---

## Enumeration members

<a id="exclusive"></a>

###  Exclusive

**Exclusive**:  = 1

*Defined in Class2/LockLevel.d.ts:10*

___
<a id="shared"></a>

###  Shared

**Shared**:  = 0

*Defined in Class2/LockLevel.d.ts:9*

___

