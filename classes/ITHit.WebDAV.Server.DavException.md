[ithit.webdav.server](Home) > [DavException](ITHit.WebDAV.Server.DavException)

# Class: DavException


Exception which can be thrown by WebDAV interface implementations.



 *__remarks__*: 

There are some other exceptions derived from this one which contain specific fields, like {@link NeedPrivilegesException}.
 


## Hierarchy

 `Error`

**↳ DavException**

↳  [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

↳  [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.DavException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.DavException#code)
* [data](ITHit.WebDAV.Server.DavException#data)
* [errorDetails](ITHit.WebDAV.Server.DavException#errordetails)
* [message](ITHit.WebDAV.Server.DavException#message)
* [name](ITHit.WebDAV.Server.DavException#name)
* [stack](ITHit.WebDAV.Server.DavException#stack)
* [Error](ITHit.WebDAV.Server.DavException#error)

### Methods

* [canGroupWith](ITHit.WebDAV.Server.DavException#cangroupwith)
* [render](ITHit.WebDAV.Server.DavException#render)
* [renderInline](ITHit.WebDAV.Server.DavException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavException**(message: *`string`*, innerException?: *[Error](ITHit.WebDAV.Server.DavException#error)*, status?: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*, errorDetails?: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*): [DavException](ITHit.WebDAV.Server.DavException)

*Defined in DavException.ts:25*


Initializes a new instance of the [DavException](ITHit.WebDAV.Server.DavException) class with a specified error message, description, status code and a reference to the inner exception that is the cause of this exception.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| message | `string` |
| `Optional` innerException | [Error](ITHit.WebDAV.Server.DavException#error) |  The exception that is the cause of the current exception, or a null reference (Nothing in Visual Basic) if no inner exception is specified. |
| `Optional` status | [DavStatus](ITHit.WebDAV.Server.DavStatus) |
| `Optional` errorDetails | [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails) |  XML element name and namespace which provides more specific information about error. |

**Returns:** [DavException](ITHit.WebDAV.Server.DavException)

___

## Properties

<a id="code"></a>

###  code

**● code**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavException.ts:18*


HTTP status code and description that will be sent to client.


___
<a id="data"></a>

###  data

**● data**: *`any`[]*

*Defined in DavException.ts:25*

___
<a id="errordetails"></a>

### `<Optional>` errorDetails

**● errorDetails**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Defined in DavException.ts:24*


Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.


___
<a id="message"></a>

###  message

**● message**: *`string`*

*Inherited from Error.message*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:904*

___
<a id="name"></a>

###  name

**● name**: *`string`*

*Inherited from Error.name*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:903*

___
<a id="stack"></a>

### `<Optional>` stack

**● stack**: * `undefined` &#124; `string`
*

*Inherited from Error.stack*

*Overrides Error.stack*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:905*

___
<a id="error"></a>

### `<Static>` Error

**● Error**: *`ErrorConstructor`*

*Defined in node_modules/typescript/lib/lib.es5.d.ts:914*

___

## Methods

<a id="cangroupwith"></a>

###  canGroupWith

▸ **canGroupWith**(other: *[DavException](ITHit.WebDAV.Server.DavException)*): `boolean`

*Defined in DavException.ts:109*


Determines whether two errors for different properties for the same item can be grouped into one as part of Multistatus response.



 *__remarks__*: 

This method shall return true if both exceptions would produce the same output in [render](ITHit.WebDAV.Server.DavException#render) method not taking into account property name.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| other | [DavException](ITHit.WebDAV.Server.DavException) |  Exception to test. |

**Returns:** `boolean`
true if exceptions can be reported as one.

___
<a id="render"></a>

###  render

▸ **render**(context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*, item: *[IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem)*, renderContent: *`boolean`*): `Promise`<`void`>

*Defined in DavException.ts:61*


Writes exception to the output writer.



 *__remarks__*: 

Full response shall be formed, including HTTP status and headers.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase). |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Instance of [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem). |
| renderContent | `boolean` |  Some methods, like "HEAD" forbid any content in response, this parameter will be false in this case and nothing shall be written in the response. |

**Returns:** `Promise`<`void`>

___
<a id="renderinline"></a>

###  renderInline

▸ **renderInline**(writer: *`any`*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `void`

*Defined in DavException.ts:93*


Writes exception as part of MultistatusException.



 *__remarks__*: 

Only body shall be written. Text in {@link Exception.message} shall be omitted because it will be written as part of [MultistatusException](ITHit.WebDAV.Server.MultistatusException) exception.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase) . |

**Returns:** `void`

___

