[ithit.webdav.server](../wiki) > [L:](l_) > [DavException](l_.davexception)

# Class: DavException

Exception which can be thrown by WebDAV interface implementations.
*__remarks__*: There are some other exceptions derived from this one which contain specific fields, like {@link NeedPrivilegesException}.

## Hierarchy

 `Exception`

**↳ DavException**

↳  [MultistatusException](l_.multistatusexception)

## Implements

* `Error`
* `IDisposable`

## Index

### Constructors

* [constructor](l_.davexception#constructor)

### Properties

* [ErrorDetails](l_.davexception#errordetails)
* [code](l_.davexception#code)
* [data](l_.davexception#data)
* [message](l_.davexception#message)
* [name](l_.davexception#name)
* [stack](l_.davexception#stack)

### Accessors

* [Code](l_.davexception#code-1)

### Methods

* [CanGroupWith](l_.davexception#cangroupwith)
* [Render](l_.davexception#render)
* [RenderInline](l_.davexception#renderinline)
* [dispose](l_.davexception#dispose)
* [toString](l_.davexception#tostring)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavException**(message: *`string`*, innerException?: *[Exception](l_.itemexceptionresponse#exception)*, status?: *[DavStatus](l_.davstatus)*, errorDetails?: *[ErrorDetails](l_.davexception#errordetails)*): [DavException](l_.davexception)

*Overrides Exception.__constructor*

*Defined in DavException.ts:30*

Initializes a new instance of the [DavException](l_.davexception) class with a specified error message, description, status code and a reference to the inner exception that is the cause of this exception.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| message | `string` |  The message that describes the error. |
| `Optional` innerException | [Exception](l_.itemexceptionresponse#exception) |  The exception that is the cause of the current exception, or a null reference (Nothing in Visual Basic) if no inner exception is specified. |
| `Optional` status | [DavStatus](l_.davstatus) |  instance that descrives the error. |
| `Optional` errorDetails | [ErrorDetails](l_.davexception#errordetails) |  XML element name and namespace which provides more specific information about error. |

**Returns:** [DavException](l_.davexception)

___

## Properties

<a id="errordetails"></a>

### `<Optional>` ErrorDetails

**● ErrorDetails**: *[ErrorDetails](l_.davexception#errordetails)*

*Defined in DavException.ts:22*

Contains XML element name and namespace which will be written to the response body. It provides more information about error which can be interpreted by clients.

___
<a id="code"></a>

###  code

**● code**: *[DavStatus](l_.davstatus)*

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

*Defined in DavException.ts:25*

HTTP status code and description that will be sent to client.

**Returns:** [DavStatus](l_.davstatus)

*Defined in DavException.ts:28*

HTTP status code and description that will be sent to client.

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [DavStatus](l_.davstatus) |

**Returns:** `void`

___

## Methods

<a id="cangroupwith"></a>

###  CanGroupWith

▸ **CanGroupWith**(other: *[DavException](l_.davexception)*): `boolean`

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

*Defined in DavException.ts:66*

Writes exception to the output writer.
*__remarks__*: Full response shall be formed, including HTTP status and headers.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| context | [DavContextBase](l_.davcontextbase) |  Instance of [DavContextBase](l_.davcontextbase). |
| item | [IHierarchyItem](l_.ihierarchyitem) |  Instance of [IHierarchyItem](l_.ihierarchyitem). |
| renderContent | `boolean` |  Some methods, like "HEAD" forbid any content in response, this parameter will be false in this case and nothing shall be written in the response. |

**Returns:** `void`

___
<a id="renderinline"></a>

###  RenderInline

▸ **RenderInline**(writer: *`any`*, context: *[DavContextBase](l_.davcontextbase)*): `void`

*Defined in DavException.ts:101*

Writes exception as part of MultistatusException.
*__remarks__*: Only body shall be written. Text in {@link Exception.message} shall be omitted because it will be written as part of [MultistatusException](l_.multistatusexception) exception.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| writer | `any` |  to which to write exception. |
| context | [DavContextBase](l_.davcontextbase) |  Instance of [DavContextBase](l_.davcontextbase) . |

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

