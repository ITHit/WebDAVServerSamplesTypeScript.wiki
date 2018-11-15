[ithit.webdav.server](Home) > [Class2](ITHit.WebDAV.Server.Class2) > [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

# Class: LockedException

## Hierarchy

↳  [DavException](ITHit.WebDAV.Server.DavException)

**↳ LockedException**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.Class2.LockedException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.Class2.LockedException#code)
* [data](ITHit.WebDAV.Server.Class2.LockedException#data)
* [errorDetails](ITHit.WebDAV.Server.Class2.LockedException#errordetails)
* [message](ITHit.WebDAV.Server.Class2.LockedException#message)
* [name](ITHit.WebDAV.Server.Class2.LockedException#name)
* [stack](ITHit.WebDAV.Server.Class2.LockedException#stack)

### Methods

* [canGroupWith](ITHit.WebDAV.Server.Class2.LockedException#cangroupwith)
* [render](ITHit.WebDAV.Server.Class2.LockedException#render)
* [renderInline](ITHit.WebDAV.Server.Class2.LockedException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new LockedException**(message?: * `undefined` &#124; `string`*): [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[constructor](ITHit.WebDAV.Server.DavException#constructor)*

*Defined in Class2/LockedException.ts:8*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` message |  `undefined` &#124; `string`|

**Returns:** [LockedException](ITHit.WebDAV.Server.Class2.LockedException)

___

## Properties

<a id="code"></a>

###  code

**● code**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[code](ITHit.WebDAV.Server.DavException#code)*

*Defined in DavException.ts:18*


HTTP status code and description that will be sent to client.


___
<a id="data"></a>

###  data

**● data**: *`any`[]*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[data](ITHit.WebDAV.Server.DavException#data)*

*Defined in DavException.ts:25*

___
<a id="errordetails"></a>

### `<Optional>` errorDetails

**● errorDetails**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[errorDetails](ITHit.WebDAV.Server.DavException#errordetails)*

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

## Methods

<a id="cangroupwith"></a>

###  canGroupWith

▸ **canGroupWith**(other: *[DavException](ITHit.WebDAV.Server.DavException)*): `boolean`

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[canGroupWith](ITHit.WebDAV.Server.DavException#cangroupwith)*

*Defined in DavException.ts:109*


Determines whether two errors for different properties for the same item can be grouped into one as part of Multistatus response.



 *__remarks__*: 

This method shall return true if both exceptions would produce the same output in [render](ITHit.WebDAV.Server.Class2.LockedException#render) method not taking into account property name.
 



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

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[render](ITHit.WebDAV.Server.DavException#render)*

*Defined in Class2/LockedException.ts:13*

**Parameters:**

| Name | Type |
| ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |
| renderContent | `boolean` |

**Returns:** `Promise`<`void`>

___
<a id="renderinline"></a>

###  renderInline

▸ **renderInline**(writer: *`any`*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `void`

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[renderInline](ITHit.WebDAV.Server.DavException#renderinline)*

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

