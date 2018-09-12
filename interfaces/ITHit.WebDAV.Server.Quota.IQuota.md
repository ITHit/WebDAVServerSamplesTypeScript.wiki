[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Quota](ITHit.WebDAV.Server.Quota) > [IQuota](ITHit.WebDAV.Server.Quota.IQuota)

# Interface: IQuota

If your server implementation needs to support quotas, this interface must be implemented by collections (items which implement [IFolder](ITHit.WebDAV.Server.Class1.IFolder) , [IPrincipalFolder](ITHit.WebDAV.Server.Acl.IPrincipalFolder) etc. interfaces). Optionally this interface can be implemented by other items depending on your requirements.

#####

## Hierarchy

**IQuota**

## Index

### Methods

* [getAvailableBytes](ITHit.WebDAV.Server.Quota.IQuota#getavailablebytes)
* [getUsedBytes](ITHit.WebDAV.Server.Quota.IQuota#getusedbytes)

---

## Methods

<a id="getavailablebytes"></a>

###  getAvailableBytes

▸ **getAvailableBytes**(): `Promise`<`number`>

*Defined in Quota/IQuota.d.ts:21*

Value in bytes representing the amount of additional disk space beyond the current allocation that can be allocated to the folder (or other item) before further allocations will be refused.

#####
*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Returns:** `Promise`<`number`>
Bytes that can be additionally allocated in folder/file.

___
<a id="getusedbytes"></a>

###  getUsedBytes

▸ **getUsedBytes**(): `Promise`<`number`>

*Defined in Quota/IQuota.d.ts:36*

Value in bytes representing the amount of space used by this folder/file and possibly a number of other similar folders/files, where the set of "similar" meets at least the criterion that allocating space to any folder/file in the set will count against the [getAvailableBytes](ITHit.WebDAV.Server.Quota.IQuota#getavailablebytes) . It MUST include the total count including usage derived from sub-items if appropriate. It SHOULD include metadata storage size if metadata storage is counted against the [getAvailableBytes](ITHit.WebDAV.Server.Quota.IQuota#getavailablebytes)

#####
*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Returns:** `Promise`<`number`>
Bytes occupied by folder/file.

___

