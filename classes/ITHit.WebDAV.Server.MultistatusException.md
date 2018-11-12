[ithit.webdav.server](Home) > [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

# Class: MultistatusException


Exception which contains errors for multiple items or properties.

## Hierarchy

↳  [DavException](ITHit.WebDAV.Server.DavException)

**↳ MultistatusException**

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.MultistatusException#constructor)

### Properties

* [code](ITHit.WebDAV.Server.MultistatusException#code)
* [data](ITHit.WebDAV.Server.MultistatusException#data)
* [errorDetails](ITHit.WebDAV.Server.MultistatusException#errordetails)
* [message](ITHit.WebDAV.Server.MultistatusException#message)
* [name](ITHit.WebDAV.Server.MultistatusException#name)
* [stack](ITHit.WebDAV.Server.MultistatusException#stack)

### Accessors

* [response](ITHit.WebDAV.Server.MultistatusException#response)

### Methods

* [addInnerException](ITHit.WebDAV.Server.MultistatusException#addinnerexception)
* [canGroupWith](ITHit.WebDAV.Server.MultistatusException#cangroupwith)
* [render](ITHit.WebDAV.Server.MultistatusException#render)
* [renderInline](ITHit.WebDAV.Server.MultistatusException#renderinline)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusException**(message?: * `undefined` &#124; `string`*): [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[constructor](ITHit.WebDAV.Server.DavException#constructor)*

*Defined in MultistatusException.ts:20*


Initializes new message.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` message |  `undefined` &#124; `string`|  Error text. |

**Returns:** [MultistatusException](ITHit.WebDAV.Server.MultistatusException)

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

## Accessors

<a id="response"></a>

###  response

getresponse(): `MultistatusResponse`

*Defined in MultistatusException.ts:18*

**Returns:** `MultistatusResponse`

___

## Methods

<a id="addinnerexception"></a>

###  addInnerException

▸ **addInnerException**(itemPath?: * `undefined` &#124; `string`*, propertyName?: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*, exception?: *[DavException](ITHit.WebDAV.Server.DavException)*, mex?: *[MultistatusException](ITHit.WebDAV.Server.MultistatusException)*): `void`

*Defined in MultistatusException.ts:38*


Addes property error.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` itemPath |  `undefined` &#124; `string`|  Item path for which property operation failed. |
| `Optional` propertyName | [PropertyName](ITHit.WebDAV.Server.PropertyName) |  Property name for which operation failed. |
| `Optional` exception | [DavException](ITHit.WebDAV.Server.DavException) |  Exception for failed operation. |
| `Optional` mex | [MultistatusException](ITHit.WebDAV.Server.MultistatusException) |  Exception to merge with. |

**Returns:** `void`

___
<a id="cangroupwith"></a>

###  canGroupWith

▸ **canGroupWith**(other: *[DavException](ITHit.WebDAV.Server.DavException)*): `boolean`

*Inherited from [DavException](ITHit.WebDAV.Server.DavException).[canGroupWith](ITHit.WebDAV.Server.DavException#cangroupwith)*

*Defined in DavException.ts:109*


Determines whether two errors for different properties for the same item can be grouped into one as part of Multistatus response.



 *__remarks__*: 

This method shall return true if both exceptions would produce the same output in [render](ITHit.WebDAV.Server.MultistatusException#render) method not taking into account property name.
 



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

*Defined in MultistatusException.ts:55*


Writes exception to the output writer.



 *__remarks__*: 

Full response shall be formed, including HTTP status and headers.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase). |
| item | [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem) |  Instance of [IHierarchyItem](ITHit.WebDAV.Server.IHierarchyItem). |
| renderContent | `boolean` |  Whether content shall be written to output. |

**Returns:** `Promise`<`void`>

___
<a id="renderinline"></a>

###  renderInline

▸ **renderInline**(writer: *`any`*, context: *[DavContextBase](ITHit.WebDAV.Server.DavContextBase)*): `void`

*Overrides [DavException](ITHit.WebDAV.Server.DavException).[renderInline](ITHit.WebDAV.Server.DavException#renderinline)*

*Defined in MultistatusException.ts:89*


Writes exception as part of MultistatusException.



 *__remarks__*: 

Only body shall be written. Text in {@link Exception.message} shall be omitted because it will be written as part of [MultistatusException](ITHit.WebDAV.Server.MultistatusException) exception.
 



**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |
| context | [DavContextBase](ITHit.WebDAV.Server.DavContextBase) |  Instance of [DavContextBase](ITHit.WebDAV.Server.DavContextBase). |

**Returns:** `void`

___

