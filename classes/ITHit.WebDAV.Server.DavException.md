[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [DavException](ITHit.WebDAV.Server.DavException)

# Class: DavException

Exception which can be thrown by WebDAV interface implementations.

#####
*__remarks__*:   
There are some other exceptions derived from this one which contain specific fields, like [NeedPrivilegesException](ITHit.WebDAV.Server.Acl.NeedPrivilegesException) .

## Hierarchy

**DavException**

↳  [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

↳  [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

↳  [InsufficientStorageException](ITHit.WebDAV.Server.Quota.InsufficientStorageException)

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.DavException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.DavException#code)
* [errorDetails](ITHit.WebDAV.Server.DavException#errordetails)

### Methods

* [canGroupWith](ITHit.WebDAV.Server.DavException#cangroupwith)
* [render](ITHit.WebDAV.Server.DavException#render)
* [renderInline](ITHit.WebDAV.Server.DavException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavException**(message: *`string`*): [DavException](ITHit.WebDAV.Server.DavException)

⊕ **new DavException**(message: *`string`*, innerException: *`Exception`*): [DavException](ITHit.WebDAV.Server.DavException)

⊕ **new DavException**(message: *`string`*, status: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): [DavException](ITHit.WebDAV.Server.DavException)

⊕ **new DavException**(message: *`string`*, innerException: *`Exception`*, status: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): [DavException](ITHit.WebDAV.Server.DavException)

⊕ **new DavException**(message: *`string`*, status: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*, errorDetails: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*): [DavException](ITHit.WebDAV.Server.DavException)

⊕ **new DavException**(message: *`string`*, innerException: *`Exception`*, status: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*, errorDetails: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*): [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.d.ts:20*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.d.ts:21*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| innerException | `Exception` |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.d.ts:22*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.d.ts:23*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| innerException | `Exception` |
| status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.d.ts:24*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |
| errorDetails | [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails) |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.d.ts:25*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |
| innerException | `Exception` |
| status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |
| errorDetails | [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails) |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

___

## Properties

<a id="code"></a>

###  code

**● code**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavException.d.ts:37*

HTTP status code and description that will be sent to client.

#####

___
<a id="errordetails"></a>

### `<Optional>` errorDetails

**● errorDetails**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Defined in DavException.d.ts:32*

Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.

#####

___

## Methods

<a id="cangroupwith"></a>

###  canGroupWith

▸ **canGroupWith**(other: *[DavException](ITHit.WebDAV.Server.DavException)*): `boolean`

*Defined in DavException.d.ts:84*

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

*Defined in DavException.d.ts:58*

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

*Defined in DavException.d.ts:73*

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

