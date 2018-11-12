[ithit.webdav.server](Home) > [DeltaV](ITHit.WebDAV.Server.DeltaV) > [AutoVersion](ITHit.WebDAV.Server.DeltaV.AutoVersion)

# Enumeration: AutoVersion


Auto versioning modes supported by item to be used with versioning unaware clients.



 *__remarks__*: 

This enumeration determines how engine responds to WebDAV client requests that attempt to modify checked-in items content or properties. Each item that support versioning can function in one of the following auto-versioning modes:
 



 *__remarks__*: 

NoAutoVersioning Mode. In this mode item must be checked-out before modifications. Clients that does not support DeltaV will not be able to modify checked-in items.
 



 *__remarks__*: 

CheckOutCheckIn Mode. In this mode any WebDAV client applications will be able to modify checked-in items on server. Potentially many versions may be created. Workflow for versioning-unaware WebDAV client:
 


 
 *__list__*: number

1.  Lock request (optional).
2.  Modification request:
3.  Auto check-out performed.
4.  Modifications performed.
5.  Auto check-in performed.
6.  Unlock request (optional).
 



 *__remarks__*: 

CheckOutUnlockedCheckIn Mode. In this mode any WebDAV client applications will be able to modify checked-in items on server. If WebDAV client locks the item prior to update, the item will be checked in during unlock. This mode reduces the number of versions created by versioning unaware clients. The item is never left checked-out. This mode is recommended if you need to support both Class 1 and Class 2 WebDAV clients. Workflow for versioning-unaware WebDAV client:

1.  Lock request (optional).
2.  Modification request:
3.  Auto check-out performed.
4.  Modifications performed.
5.  Auto check-in performed if item not locked.
6.  Unlock request (optional).
7.  Check-in performed.
8.  Unlock performed.
 



 *__remarks__*: 

CheckOut Mode. In this mode any WebDAV client applications will be able to modify checked-in items on server. If the item was not locked before the update it will be left in checked-out state after modifications. Workflow for versioning-unaware WebDAV client:

1.  Lock request (optional).
2.  Modification request:
3.  Auto check-out performed.
4.  Modifications performed.
5.  Unlock request (optional).
6.  Check-in performed.
7.  Unlock performed.
 



 *__remarks__*: 

LockedCheckOut Mode. Only WebDAV client applications that lock item before the update will be able to modify checked-in item. This mode minimizes amount of versions created by versioning unaware clients. Class 1 WebDAV applications will not be able to modify checked-in items. Workflow for versioning-unaware WebDAV client:

1.  Lock request (required).
2.  Modification request:
3.  Auto check-out performed.
4.  Modifications performed.
5.  Unlock request (required).
6.  Check-in performed.
7.  Unlock performed.
 


## Index

### Enumeration members

* [checkOut](ITHit.WebDAV.Server.DeltaV.AutoVersion#checkout)
* [checkOutCheckIn](ITHit.WebDAV.Server.DeltaV.AutoVersion#checkoutcheckin)
* [checkOutUnlockedCheckIn](ITHit.WebDAV.Server.DeltaV.AutoVersion#checkoutunlockedcheckin)
* [lockedCheckOut](ITHit.WebDAV.Server.DeltaV.AutoVersion#lockedcheckout)
* [noAutoVersioning](ITHit.WebDAV.Server.DeltaV.AutoVersion#noautoversioning)

---

## Enumeration members

<a id="checkout"></a>

###  checkOut

**checkOut**:  = 3

*Defined in DeltaV/AutoVersion.ts:85*


If client tries to modify checked-in item, engine will automatically call [IVersionableItem.checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout). The [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) will not be called.



 *__remarks__*: 

If item is locked, [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) will be called before the [ILock.unlock](ITHit.WebDAV.Server.Class2.ILock#unlock). If lock expires you must check-in item manually.
 



___
<a id="checkoutcheckin"></a>

###  checkOutCheckIn

**checkOutCheckIn**:  = 1

*Defined in DeltaV/AutoVersion.ts:68*


Before any item modification (such as changing content or properties) by versioning unaware client engine will call [IVersionableItem.checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout). After the item is modified [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) will be called.



 *__remarks__*: 

This potentially can create a lot of versions.
 



___
<a id="checkoutunlockedcheckin"></a>

###  checkOutUnlockedCheckIn

**checkOutUnlockedCheckIn**:  = 2

*Defined in DeltaV/AutoVersion.ts:77*


If client tries to modify checked-in item, engine will automatically call [IVersionableItem.checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout). If item is not locked engine will call [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) when modification completes.



 *__remarks__*: 

If item is locked, [IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) will be called before the [ILock.unlock](ITHit.WebDAV.Server.Class2.ILock#unlock). If lock expires you must check-in item manually.
 



___
<a id="lockedcheckout"></a>

###  lockedCheckOut

**lockedCheckOut**:  = 4

*Defined in DeltaV/AutoVersion.ts:94*


If client tries to modify locked checked-in item, engine will automatically call [IVersionableItem.checkOut](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkout).



 *__remarks__*: 

[IVersionableItem.checkIn](ITHit.WebDAV.Server.DeltaV.IVersionableItem#checkin) will be called before the [ILock.unlock](ITHit.WebDAV.Server.Class2.ILock#unlock). If lock expires you must check-in item manually.
 



 *__remarks__*: 

If item is not locked - update request will fail.
 



___
<a id="noautoversioning"></a>

###  noAutoVersioning

**noAutoVersioning**:  = 0

*Defined in DeltaV/AutoVersion.ts:60*


Auto versioning is not supported for checked-in items. Modification requests of versioning unaware clients will fail if item was not checked-out.


___

