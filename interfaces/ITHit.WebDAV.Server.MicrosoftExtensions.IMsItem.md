[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [MicrosoftExtensions](ITHit.WebDAV.Server.MicrosoftExtensions) > [IMsItem](ITHit.WebDAV.Server.MicrosoftExtensions.IMsItem)

# Interface: IMsItem

Implement this interface if your repository will be viewed by Windows Explorer, so it is possible to view/modify attributes of files/folders.

#####

## Hierarchy

**IMsItem**

## Index

### Methods

* [getFileAttributes](ITHit.WebDAV.Server.MicrosoftExtensions.IMsItem#getfileattributes)
* [setFileAttributes](ITHit.WebDAV.Server.MicrosoftExtensions.IMsItem#setfileattributes)

---

## Methods

<a id="getfileattributes"></a>

###  getFileAttributes

▸ **getFileAttributes**(): `Promise`<`number`>

*Defined in MicrosoftExtensions/IMsItem.d.ts:15*

Retrieves file attributes.

#####

**Returns:** `Promise`<`number`>
File attributes.

___
<a id="setfileattributes"></a>

###  setFileAttributes

▸ **setFileAttributes**(value: *`number`*): `Promise`<`void`>

*Defined in MicrosoftExtensions/IMsItem.d.ts:27*

Updates file attributes.

#####
*__throws__*: [LockedException](ITHit.WebDAV.Server.Class2.LockedException) This item was locked. Client did not provide the lock token.

*__throws__*: \[NeedPrivilegesException\]{@link ITHit.WebDAV.Server.Acl.NeedPrivilegesException} The user doesn't have enough privileges.

*__throws__*: [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException) Quota limit is reached.

*__throws__*: [DavException](ITHit.WebDAV.Server.DavException) In other cases.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| value | `number` |  File attributes. |

**Returns:** `Promise`<`void`>
.

___

