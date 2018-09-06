[ithit.webdav.server](../wiki) > [L:](l_) > [MultistatusException](l_.multistatusexception)

# Class: MultistatusException

Exception which contains errors for multiple items or properties.

## Hierarchy

↳  [DavException](l_.davexception)

**↳ MultistatusException**

## Implements

* `Error`
* `IDisposable`

## Index

### Constructors

* [constructor](l_.multistatusexception#constructor)

### Properties

* [ErrorDetails](l_.multistatusexception#errordetails)
* [code](l_.multistatusexception#code)
* [data](l_.multistatusexception#data)
* [message](l_.multistatusexception#message)
* [name](l_.multistatusexception#name)
* [stack](l_.multistatusexception#stack)

### Accessors

* [Code](l_.multistatusexception#code-1)
* [Response](l_.multistatusexception#response)

### Methods

* [AddInnerException](l_.multistatusexception#addinnerexception)
* [CanGroupWith](l_.multistatusexception#cangroupwith)
* [Render](l_.multistatusexception#render)
* [RenderInline](l_.multistatusexception#renderinline)
* [dispose](l_.multistatusexception#dispose)
* [toString](l_.multistatusexception#tostring)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusException**(message?: * `undefined` &#124; `string`*): [MultistatusException](l_.multistatusexception)

*Overrides [DavException](l_.davexception).[constructor](l_.davexception#constructor)*

*Defined in MultistatusException.ts:20*

Initializes new message.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` message |  `undefined` &#124; `string`|  Error text. |

**Returns:** [MultistatusException](l_.multistatusexception)

___

## Properties

<a id="errordetails"></a>

### `<Optional>` ErrorDetails

**● ErrorDetails**: *[ErrorDetails](l_.multistatusexception#errordetails)*

*Inherited from [DavException](l_.davexception).[ErrorDetails](l_.davexception#errordetails)*

*Defined in DavException.ts:22*

Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.

___
<a id="code"></a>

###  code

**● code**: *[DavStatus](l_.davstatus)*

*Inherited from [DavException](l_.davexception).[code](l_.davexception#code)*

*Defined in DavException.ts:16*

___
<a id="data"></a>

###  data

**● data**: *`IMap`<`any`>*

*Inherited from Exception.data*

*Defined in node_typescript-dotnet-commonjs/System/Exception.d.ts:23*

___
<a id="message"></a>

###  message

**● message**: *`string`*

*Inherited from Exception.message*

*Defined in node_typescript-dotnet-commonjs/System/Exception.d.ts:16*

___
<a id="name"></a>

###  name

**● name**: *`string`*

*Inherited from Exception.name*

*Defined in node_typescript-dotnet-commonjs/System/Exception.d.ts:21*

A string representation of the error type. The default is 'Error'.

___
<a id="stack"></a>

###  stack

**● stack**: *`string`*

*Inherited from Exception.stack*

*Defined in node_typescript-dotnet-commonjs/System/Exception.d.ts:22*

___

## Accessors

<a id="code-1"></a>

###  Code

getCode(): [DavStatus](l_.davstatus)setCode(value: *[DavStatus](l_.davstatus)*): `void`

*Inherited from [DavException](l_.davexception).[Code](l_.davexception#code-1)*

*Defined in DavException.ts:25*

HTTP status code and description that will be sent to client.

**Returns:** [DavStatus](l_.davstatus)

*Inherited from [DavException](l_.davexception).[Code](l_.davexception#code-1)*

*Defined in DavException.ts:28*

HTTP status code and description that will be sent to client.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [DavStatus](l_.davstatus) |

**Returns:** `void`

___
<a id="response"></a>

###  Response

getResponse(): [MultistatusResponse](l_.multistatusresponse)

*Defined in MultistatusException.ts:52*

**Returns:** [MultistatusResponse](l_.multistatusresponse)

___

## Methods

<a id="addinnerexception"></a>

###  AddInnerException

▸ **AddInnerException**(itemPath?: * `undefined` &#124; `string`*, propertyName?: *[PropertyName](l_.propertyname)*, exception?: *[DavException](l_.davexception)*, mex?: *[MultistatusException](l_.multistatusexception)*): `void`

*Defined in MultistatusException.ts:37*

Addes property error.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` itemPath |  `undefined` &#124; `string`|  Item path for which property operation failed. |
| `Optional` propertyName | [PropertyName](l_.propertyname) |  Property name for which operation failed. |
| `Optional` exception | [DavException](l_.davexception) |  Exception for failed operation. |
| `Optional` mex | [MultistatusException](l_.multistatusexception) |  Exception to merge with. |

**Returns:** `void`

___
<a id="cangroupwith"></a>

###  CanGroupWith

▸ **CanGroupWith**(other: *[DavException](l_.davexception)*): `boolean`

*Inherited from [DavException](l_.davexception).[CanGroupWith](l_.davexception#cangroupwith)*

*Defined in DavException.ts:118*

Determines whether two errors for different properties for the same item can be grouped into one as part of Multistatus response.
*__remarks__*: This method shall return true if both exceptions would produce the same output in @see Render method not taking into account property name.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| other | [DavException](l_.davexception) |  Exception to test. |

**Returns:** `boolean`
true if exceptions can be reported as one.

___
<a id="render"></a>

###  Render

▸ **Render**(context: *[DavContextBase](l_.davcontextbase)*, item: *[IHierarchyItem](l_.ihierarchyitem)*, renderContent: *`boolean`*): `void`

*Overrides [DavException](l_.davexception).[Render](l_.davexception#render)*

*Defined in MultistatusException.ts:72*

Writes exception to the output writer.
*__remarks__*: Full response shall be formed, including HTTP status and headers.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |  Instance of [DavContextBase](l_.davcontextbase). |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Instance of [IHierarchyItem](l_.ihierarchyitem). |
| renderContent | `boolean` |  Whether content shall be written to output. |

**Returns:** `void`

___
<a id="renderinline"></a>

###  RenderInline

▸ **RenderInline**(writer: *`any`*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Overrides [DavException](l_.davexception).[RenderInline](l_.davexception#renderinline)*

*Defined in MultistatusException.ts:102*

Writes exception as part of MultistatusException.
*__remarks__*: Only body shall be written. Text in {@link Exception.Message} shall be omitted because it will be written as part of [MultistatusException](l_.multistatusexception) exception.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  to which to write exception. |
| context | [DavContextBase](l_.davcontextbase) |  Instance of [DavContextBase](l_.davcontextbase). |

**Returns:** `void`

___
<a id="dispose"></a>

###  dispose

▸ **dispose**(): `void`

*Inherited from Exception.dispose*

*Defined in node_typescript-dotnet-commonjs/System/Exception.d.ts:44*

Clears the data object.

**Returns:** `void`

___
<a id="tostring"></a>

###  toString

▸ **toString**(): `string`

*Inherited from Exception.toString*

*Defined in node_typescript-dotnet-commonjs/System/Exception.d.ts:39*

The string representation of the Exception instance.

**Returns:** `string`

___

