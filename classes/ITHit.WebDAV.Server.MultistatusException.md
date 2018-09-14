[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

# Class: MultistatusException

Exception which contains errors for multiple items or properties.

#####

## Hierarchy

 [DavException](ITHit.WebDAV.Server.DavException)

**↳ MultistatusException**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.MultistatusException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.MultistatusException#code)
* [errorDetails](ITHit.WebDAV.Server.MultistatusException#errordetails)

### Methods

* [addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception)
* [canGroupWith](ITHit.WebDAV.Server.MultistatusException#cangroupwith)
* [render](ITHit.WebDAV.Server.MultistatusException#render)
* [renderInline](ITHit.WebDAV.Server.MultistatusException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusException**(message: *`string`*): [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[constructor](ITHit.WebDAV.Server.DavException#constructor)*

*Defined in MultistatusException.d.ts:18*

**Parameters:**

| Param | Type |
| ------ | ------ |
| message | `string` |

**Returns:** [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

___

## Properties

<a id="code"></a>

###  code

**● code**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[code](ITHit.WebDAV.Server.DavException#code)*

*Defined in DavException.d.ts:37*

HTTP status code and description that will be sent to client.

#####

___
<a id="errordetails"></a>

### `<Optional>` errorDetails

**● errorDetails**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[errorDetails](ITHit.WebDAV.Server.DavException#errordetails)*

*Defined in DavException.d.ts:32*

Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.

#####

___

## Methods

<a id="addinnerexception"></a>

###  addInnerException

▸ **addInnerException**(mex: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `void`

▸ **addInnerException**(itemPath: *`string`*, exception: *[DavException](ITHit.WebDAV.Server.DavException)*): `void`

▸ **addInnerException**(itemPath: *`string`*, propertyName: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*, exception: *[DavException](ITHit.WebDAV.Server.DavException)*): `void`

*Defined in MultistatusException.d.ts:26*

Adds all errors from exception to this one.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| mex | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  Exception to merge with. |

**Returns:** `void`

*Defined in MultistatusException.d.ts:34*

Adds item error.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  tem path for which operation failed. |
| exception | [DavException](ITHit.WebDAV.Server.DavException) |  Exception for failed operation. |

**Returns:** `void`

*Defined in MultistatusException.d.ts:43*

Addes property error.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| itemPath | `string` |  Item path for which property operation failed. |
| propertyName | [PropertyName](ITHit.WebDAV.Server.PropertyName) |  Property name for which operation failed. |
| exception | [DavException](ITHit.WebDAV.Server.DavException) |  Exception for failed operation. |

**Returns:** `void`

___
<a id="cangroupwith"></a>

###  canGroupWith

▸ **canGroupWith**(other: *[DavException](ITHit.WebDAV.Server.DavException)*): `boolean`

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[canGroupWith](ITHit.WebDAV.Server.DavException#cangroupwith)*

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

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[render](ITHit.WebDAV.Server.DavException#render)*

*Defined in MultistatusException.d.ts:64*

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
| renderContent | `boolean` |  Whether content shall be written to output. |

**Returns:** `Promise`<`void`>

___
<a id="renderinline"></a>

###  renderInline

▸ **renderInline**(writer: *`any`*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `Promise`<`void`>

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[renderInline](ITHit.WebDAV.Server.DavException#renderinline)*

*Defined in MultistatusException.d.ts:79*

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

