[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Quota](ITHit.WebDAV.Server.Quota) > [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException)

# Class: InsufficientStorageException

Shall be thrown if quota limits are exceeded or there is no physical space left.

#####

## Hierarchy

 [DavException](ITHit.WebDAV.Server.DavException)

**↳ InsufficientStorageException**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Quota.InsufficientStorageException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.Quota.InsufficientStorageException#code)
* [errorDetails](ITHit.WebDAV.Server.Quota.InsufficientStorageException#errordetails)
* [QUOTA_NOT_EXCEEDED](ITHit.WebDAV.Server.Quota.InsufficientStorageException#quota_not_exceeded)
* [SUFFICIENT_DISK_SPACE](ITHit.WebDAV.Server.Quota.InsufficientStorageException#sufficient_disk_space)

### Methods

* [canGroupWith](ITHit.WebDAV.Server.Quota.InsufficientStorageException#cangroupwith)
* [render](ITHit.WebDAV.Server.Quota.InsufficientStorageException#render)
* [renderInline](ITHit.WebDAV.Server.Quota.InsufficientStorageException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new InsufficientStorageException**(message: *`string`*, reason: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*): [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException)

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[constructor](ITHit.WebDAV.Server.DavException#constructor)*

*Defined in Quota/InsufficientStorageException.d.ts:10*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| reason | [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails) |

**Returns:** [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException)

___

## Properties

<a id="code"></a>

###  code

**● code**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[code](ITHit.WebDAV.Server.DavException#code)*

*Defined in DavException.d.ts:31*

HTTP status code and description that will be sent to client.

#####

___
<a id="errordetails"></a>

### `<Optional>` errorDetails

**● errorDetails**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[errorDetails](ITHit.WebDAV.Server.DavException#errordetails)*

*Defined in DavException.d.ts:26*

Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.

#####

___
<a id="quota_not_exceeded"></a>

### `<Static>` QUOTA_NOT_EXCEEDED

**● QUOTA_NOT_EXCEEDED**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Defined in Quota/InsufficientStorageException.d.ts:16*

Quota was exceeded.

#####

___
<a id="sufficient_disk_space"></a>

### `<Static>` SUFFICIENT_DISK_SPACE

**● SUFFICIENT_DISK_SPACE**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Defined in Quota/InsufficientStorageException.d.ts:21*

There is insufficient physical space to execute the request.

#####

___

## Methods

<a id="cangroupwith"></a>

###  canGroupWith

▸ **canGroupWith**(other: *[DavException](ITHit.WebDAV.Server.DavException)*): `boolean`

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[canGroupWith](ITHit.WebDAV.Server.DavException#cangroupwith)*

*Defined in DavException.d.ts:78*

Determines whether two errors for different properties for the same item can be grouped into one as part of Multistatus response.

#####
*__remarks__*:   
This method shall return true if both exceptions would produce the same output in method not taking into account property name.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| other | [DavException](ITHit.WebDAV.Server.DavException) |  Exception to test. |

**Returns:** `boolean`
<c>true</c> if exceptions can be reported as one.

___
<a id="render"></a>

###  render

▸ **render**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, renderContent: *`boolean`*): `Promise`<`void`>

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[render](ITHit.WebDAV.Server.DavException#render)*

*Defined in DavException.d.ts:52*

Writes exception to the output writer.

#####
*__remarks__*:   
Full response shall be formed, including HTTP status and headers. `<![CDATA[ HTTP/1.1 409 Conflict Content-Type: text/xml; charset="utf-8" Content-Length: 97`

`<D:error xmlns:D="DAV:"> <D:must-be-checked-out/> <D:responsedescription>Item must be checked out. ]]>`

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase) . |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Instance of [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) . |
| renderContent | `boolean` |  Some methods, like "HEAD" forbid any content in response, this parameter will be <c>false</c> in this case and nothing shall be written in the response. |

**Returns:** `Promise`<`void`>

___
<a id="renderinline"></a>

###  renderInline

▸ **renderInline**(writer: *`any`*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `Promise`<`void`>

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[renderInline](ITHit.WebDAV.Server.DavException#renderinline)*

*Defined in DavException.d.ts:67*

Writes exception as part of MultistatusException.

#####
*__remarks__*:   
Only body shall be written. Text in [message](System.Exception#message) shall be omitted because it will be written as part of [MultistatusException](ITHit.WebDAV.Server.MultistatusException) exception. `]]>`

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  (System.Xml.XmlWriter) to which to write exception. |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase) . |

**Returns:** `Promise`<`void`>

___

