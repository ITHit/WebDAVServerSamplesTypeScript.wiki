[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [Class2](ITHit.WebDAV.Server.Class2) > [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

# Class: LockedException

This exception shall be thrown in cases when item is locked and client didn't provide lock token or if the item is already locked.

#####

## Hierarchy

 [DavException](ITHit.WebDAV.Server.DavException)

**↳ LockedException**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Class2.LockedException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.Class2.LockedException#code)
* [errorDetails](ITHit.WebDAV.Server.Class2.LockedException#errordetails)

### Methods

* [canGroupWith](ITHit.WebDAV.Server.Class2.LockedException#cangroupwith)
* [render](ITHit.WebDAV.Server.Class2.LockedException#render)
* [renderInline](ITHit.WebDAV.Server.Class2.LockedException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockedException**(message: *`string`*): [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[constructor](ITHit.WebDAV.Server.DavException#constructor)*

*Defined in Class2/LockedException.d.ts:11*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |

**Returns:** [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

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

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[render](ITHit.WebDAV.Server.DavException#render)*

*Defined in Class2/LockedException.d.ts:21*

Writes exception to the output writer.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase) . |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Instance of [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) . |
| renderContent | `boolean` |  Whether contents shall be written to output. |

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

