[ithit.webdav.server](../wiki) > [MultistatusException](multistatusexception)

# Class: MultistatusException

Exception which contains errors for multiple items or properties.

## Hierarchy

↳  [DavException](davexception)

**↳ MultistatusException**

## Implements

* `Error`
* `IDisposable`

## Index

### Constructors

* [constructor](multistatusexception#constructor)

### Properties

* [ErrorDetails](multistatusexception#errordetails)
* [code](multistatusexception#code)
* [data](multistatusexception#data)
* [message](multistatusexception#message)
* [name](multistatusexception#name)
* [stack](multistatusexception#stack)

### Accessors

* [Code](multistatusexception#code-1)
* [Response](multistatusexception#response)

### Methods

* [AddInnerException](multistatusexception#addinnerexception)
* [CanGroupWith](multistatusexception#cangroupwith)
* [Render](multistatusexception#render)
* [RenderInline](multistatusexception#renderinline)
* [dispose](multistatusexception#dispose)
* [toString](multistatusexception#tostring)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new MultistatusException**(message?: * `undefined` &#124; `string`*): [MultistatusException](multistatusexception)

*Overrides [DavException](davexception).[constructor](davexception#constructor)*

*Defined in MultistatusException.ts:20*

Initializes new message.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` message |  `undefined` &#124; `string`|  Error text. |

**Returns:** [MultistatusException](multistatusexception)

___

## Properties

<a id="errordetails"></a>

### `<Optional>` ErrorDetails

**● ErrorDetails**: *[ErrorDetails](multistatusexception#errordetails)*

*Inherited from [DavException](davexception).[ErrorDetails](davexception#errordetails)*

*Defined in DavException.ts:22*

Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.

___
<a id="code"></a>

###  code

**● code**: *[DavStatus](davstatus)*

*Inherited from [DavException](davexception).[code](davexception#code)*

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

getCode(): [DavStatus](davstatus)setCode(value: *[DavStatus](davstatus)*): `void`

*Inherited from [DavException](davexception).[Code](davexception#code-1)*

*Defined in DavException.ts:25*

HTTP status code and description that will be sent to client.

**Returns:** [DavStatus](davstatus)

*Inherited from [DavException](davexception).[Code](davexception#code-1)*

*Defined in DavException.ts:28*

HTTP status code and description that will be sent to client.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [DavStatus](davstatus) |

**Returns:** `void`

___
<a id="response"></a>

###  Response

getResponse(): [MultistatusResponse](impl.multistatusresponse)

*Defined in MultistatusException.ts:52*

**Returns:** [MultistatusResponse](impl.multistatusresponse)

___

## Methods

<a id="addinnerexception"></a>

###  AddInnerException

▸ **AddInnerException**(itemPath?: * `undefined` &#124; `string`*, propertyName?: *[PropertyName](propertyname)*, exception?: *[DavException](davexception)*, mex?: *[MultistatusException](multistatusexception)*): `void`

*Defined in MultistatusException.ts:37*

Addes property error.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` itemPath |  `undefined` &#124; `string`|  Item path for which property operation failed. |
| `Optional` propertyName | [PropertyName](propertyname) |  Property name for which operation failed. |
| `Optional` exception | [DavException](davexception) |  Exception for failed operation. |
| `Optional` mex | [MultistatusException](multistatusexception) |  Exception to merge with. |

**Returns:** `void`

___
<a id="cangroupwith"></a>

###  CanGroupWith

▸ **CanGroupWith**(other: *[DavException](davexception)*): `boolean`

*Inherited from [DavException](davexception).[CanGroupWith](davexception#cangroupwith)*

*Defined in DavException.ts:118*

Determines whether two errors for different properties for the same item can be grouped into one as part of Multistatus response.

*__remarks__*: This method shall return true if both exceptions would produce the same output in @see Render method not taking into account property name.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| other | [DavException](davexception) |  Exception to test. |

**Returns:** `boolean`
true if exceptions can be reported as one.

___
<a id="render"></a>

###  Render

▸ **Render**(context: *[DavContextBase](davcontextbase)*, item: *[IHierarchyItem](ihierarchyitem)*, renderContent: *`boolean`*): `void`

*Overrides [DavException](davexception).[Render](davexception#render)*

*Defined in MultistatusException.ts:72*

Writes exception to the output writer.

*__remarks__*: Full response shall be formed, including HTTP status and headers.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](davcontextbase) |  Instance of [DavContextBase](davcontextbase). |
| item | [IHierarchyItem](ihierarchyitem) |  Instance of [IHierarchyItem](ihierarchyitem). |
| renderContent | `boolean` |  Whether content shall be written to output. |

**Returns:** `void`

___
<a id="renderinline"></a>

###  RenderInline

▸ **RenderInline**(writer: *`any`*, context: *[DavContextBase](davcontextbase)*): `void`

*Overrides [DavException](davexception).[RenderInline](davexception#renderinline)*

*Defined in MultistatusException.ts:102*

Writes exception as part of MultistatusException.

*__remarks__*: Only body shall be written. Text in {@link Exception.Message} shall be omitted because it will be written as part of [MultistatusException](multistatusexception) exception.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  to which to write exception. |
| context | [DavContextBase](davcontextbase) |  Instance of [DavContextBase](davcontextbase). |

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

