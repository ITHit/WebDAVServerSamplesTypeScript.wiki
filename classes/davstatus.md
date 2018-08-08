[ithit.webdav.server](../README.md) > [DavStatus](../classes/davstatus.md)

# Class: DavStatus

Represents HTTP status code with description.

## Hierarchy

**DavStatus**

## Implements

* `IEquatable`<[DavStatus](davstatus.md)>

## Index

### Constructors

* [constructor](davstatus.md#constructor)

### Properties

* [Code](davstatus.md#code)
* [Description](davstatus.md#description)
* [BAD_REQUEST](davstatus.md#bad_request)
* [CONFLICT](davstatus.md#conflict)
* [CREATED](davstatus.md#created)
* [FAILED_DEPENDENCY](davstatus.md#failed_dependency)
* [FORBIDDEN](davstatus.md#forbidden)
* [FOUND](davstatus.md#found)
* [INSUFFICIENT_STORAGE](davstatus.md#insufficient_storage)
* [INTERNAL_ERROR](davstatus.md#internal_error)
* [LOCKED](davstatus.md#locked)
* [MOVED_PERMANENTLY](davstatus.md#moved_permanently)
* [MULTISTATUS](davstatus.md#multistatus)
* [NOT_ALLOWED](davstatus.md#not_allowed)
* [NOT_FOUND](davstatus.md#not_found)
* [NOT_IMPLEMENTED](davstatus.md#not_implemented)
* [NOT_MODIFIED](davstatus.md#not_modified)
* [NO_CONTENT](davstatus.md#no_content)
* [OK](davstatus.md#ok)
* [PARTIAL_CONTENT](davstatus.md#partial_content)
* [PRECONDITION_FAILED](davstatus.md#precondition_failed)
* [UNAUTHORIZED](davstatus.md#unauthorized)
* [UNSUPPORTED_MEDIA_TYPE](davstatus.md#unsupported_media_type)

### Accessors

* [HttpString](davstatus.md#httpstring)

### Methods

* [GetHashCode](davstatus.md#gethashcode)
* [equals](davstatus.md#equals)
* [Equality](davstatus.md#equality)
* [Unequality](davstatus.md#unequality)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavStatus**(code: *`number`*, description: *`string`*): [DavStatus](davstatus.md)

*Defined in DavStatus.ts:119*

Initializes a new instance of the DavStatus struct.

**Parameters:**

| Param | Type |
| ------ | ------ |
| code | `number` |
| description | `string` |

**Returns:** [DavStatus](davstatus.md)

___

## Properties

<a id="code"></a>

###  Code

**● Code**: *`number`*

*Defined in DavStatus.ts:111*

HTTP status code.

___
<a id="description"></a>

###  Description

**● Description**: *`string`*

*Defined in DavStatus.ts:114*

Status description.

___
<a id="bad_request"></a>

### `<Static>` BAD_REQUEST

**● BAD_REQUEST**: *[DavStatus](davstatus.md)* =  new DavStatus(400, "Bad Request")

*Defined in DavStatus.ts:58*

The request could not be understood by the server due to malformed syntax.

___
<a id="conflict"></a>

### `<Static>` CONFLICT

**● CONFLICT**: *[DavStatus](davstatus.md)* =  new DavStatus(409, "Conflict")

*Defined in DavStatus.ts:19*

The request could not be completed due to a conflict with the current state of the resource.

___
<a id="created"></a>

### `<Static>` CREATED

**● CREATED**: *[DavStatus](davstatus.md)* =  new DavStatus(201, "Created")

*Defined in DavStatus.ts:22*

The request has been fulfilled and resulted in a new resource being created.

___
<a id="failed_dependency"></a>

### `<Static>` FAILED_DEPENDENCY

**● FAILED_DEPENDENCY**: *[DavStatus](davstatus.md)* =  new DavStatus(424, "Failed Dependency")

*Defined in DavStatus.ts:31*

This status code means that the method could not be performed on the resource because the requested action depended on another action and that action failed. For example, if a command in a PROPPATCH method fails, then, at minimum, the rest of the commands will also fail with 424 (Failed Dependency).

___
<a id="forbidden"></a>

### `<Static>` FORBIDDEN

**● FORBIDDEN**: *[DavStatus](davstatus.md)* =  new DavStatus(403, "Forbidden")

*Defined in DavStatus.ts:79*

The server understood the request, but is refusing to fulfill it.

___
<a id="found"></a>

### `<Static>` FOUND

**● FOUND**: *[DavStatus](davstatus.md)* =  new DavStatus(302, "Found")

*Defined in DavStatus.ts:101*

The requested resource resides temporarily under a different URI.

___
<a id="insufficient_storage"></a>

### `<Static>` INSUFFICIENT_STORAGE

**● INSUFFICIENT_STORAGE**: *[DavStatus](davstatus.md)* =  new DavStatus(507, "Insufficient Storage")

*Defined in DavStatus.ts:108*

The 507 (Insufficient Storage) status code means the method could not be performed on the resource because the server is unable to store the representation needed to successfully complete the request.

___
<a id="internal_error"></a>

### `<Static>` INTERNAL_ERROR

**● INTERNAL_ERROR**: *[DavStatus](davstatus.md)* =  new DavStatus(500, "Internal server error")

*Defined in DavStatus.ts:55*

The server encountered an unexpected condition which prevented it from fulfilling the request.

___
<a id="locked"></a>

### `<Static>` LOCKED

**● LOCKED**: *[DavStatus](davstatus.md)* =  new DavStatus(423, "Locked")

*Defined in DavStatus.ts:37*

This status code means the source or destination resource of a method is locked.

___
<a id="moved_permanently"></a>

### `<Static>` MOVED_PERMANENTLY

**● MOVED_PERMANENTLY**: *[DavStatus](davstatus.md)* =  new DavStatus(301, "Moved Permanently")

*Defined in DavStatus.ts:98*

The requested resource resides permanently under a different URI.
*__remarks__*: The requested resource has been assigned a new permanent URI and any future references to this resource SHOULD use one of the returned URIs. Clients with link editing capabilities ought to automatically re-link references to the Request-URI to one or more of the new references returned by the server, where possible. This response is cacheable unless indicated otherwise.

___
<a id="multistatus"></a>

### `<Static>` MULTISTATUS

**● MULTISTATUS**: *[DavStatus](davstatus.md)* =  new DavStatus(207, "Multi-Status")

*Defined in DavStatus.ts:64*

The 207 (Multi-Status) status code provides status for multiple independent operations.

___
<a id="not_allowed"></a>

### `<Static>` NOT_ALLOWED

**● NOT_ALLOWED**: *[DavStatus](davstatus.md)* =  new DavStatus(405, "Method Not Allowed")

*Defined in DavStatus.ts:46*

The method specified in the Request-Line is not allowed for the resource identified by the Request-URI.

___
<a id="not_found"></a>

### `<Static>` NOT_FOUND

**● NOT_FOUND**: *[DavStatus](davstatus.md)* =  new DavStatus(404, "Not Found")

*Defined in DavStatus.ts:67*

The server has not found anything matching the Request-URI.

___
<a id="not_implemented"></a>

### `<Static>` NOT_IMPLEMENTED

**● NOT_IMPLEMENTED**: *[DavStatus](davstatus.md)* =  new DavStatus(501, "Not Implemented")

*Defined in DavStatus.ts:86*

The server does not support the functionality required to fulfill the request. This is the appropriate response when the server does not recognize the request method and is not capable of supporting it for any resource.

___
<a id="not_modified"></a>

### `<Static>` NOT_MODIFIED

**● NOT_MODIFIED**: *[DavStatus](davstatus.md)* =  new DavStatus(304, "Not Modified")

*Defined in DavStatus.ts:73*

If the client has performed a conditional GET request and access is allowed, but the document has not been modified, the server SHOULD respond with this status code.

___
<a id="no_content"></a>

### `<Static>` NO_CONTENT

**● NO_CONTENT**: *[DavStatus](davstatus.md)* =  new DavStatus(204, "No Content")

*Defined in DavStatus.ts:43*

The server has fulfilled the request but does not need to return an entity-body, and might want to return updated metainformation.

___
<a id="ok"></a>

### `<Static>` OK

**● OK**: *[DavStatus](davstatus.md)* =  new DavStatus(200, "OK")

*Defined in DavStatus.ts:13*

Successful result.

___
<a id="partial_content"></a>

### `<Static>` PARTIAL_CONTENT

**● PARTIAL_CONTENT**: *[DavStatus](davstatus.md)* =  new DavStatus(206, "Partial Content")

*Defined in DavStatus.ts:76*

The server has fulfilled the partial GET request for the resource.

___
<a id="precondition_failed"></a>

### `<Static>` PRECONDITION_FAILED

**● PRECONDITION_FAILED**: *[DavStatus](davstatus.md)* =  new DavStatus(412, "Precondition Failed")

*Defined in DavStatus.ts:52*

The precondition given in one or more of the request-header fields evaluated to false when it was tested on the server.

___
<a id="unauthorized"></a>

### `<Static>` UNAUTHORIZED

**● UNAUTHORIZED**: *[DavStatus](davstatus.md)* =  new DavStatus(401, "Unauthorized")

*Defined in DavStatus.ts:16*

The request requires user authentication.

___
<a id="unsupported_media_type"></a>

### `<Static>` UNSUPPORTED_MEDIA_TYPE

**● UNSUPPORTED_MEDIA_TYPE**: *[DavStatus](davstatus.md)* =  new DavStatus(415, "Unsupported media type")

*Defined in DavStatus.ts:92*

The server is refusing to service the request because the entity of the request is in a format not supported by the requested resource for the requested method.

___

## Accessors

<a id="httpstring"></a>

###  HttpString

getHttpString(): `string`

*Defined in DavStatus.ts:117*

Formats status as HTTP string.

**Returns:** `string`

___

## Methods

<a id="gethashcode"></a>

###  GetHashCode

▸ **GetHashCode**(): `number`

*Defined in DavStatus.ts:173*

Returns the hash code for this instance.

**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___
<a id="equals"></a>

###  equals

▸ **equals**(obj: *`Object`*): `boolean`

*Defined in DavStatus.ts:157*

Indicates whether this instance and a specified object are equal.

**Parameters:**

| Param | Type |
| ------ | ------ |
| obj | `Object` |

**Returns:** `boolean`
true if obj and this instance are the same type and represent the same value; otherwise, false.

___
<a id="equality"></a>

### `<Static>` Equality

▸ **Equality**(left: *[DavStatus](davstatus.md)*, right: *[DavStatus](davstatus.md)*): `boolean`

*Defined in DavStatus.ts:138*

Equality operator.

**Parameters:**

| Param | Type |
| ------ | ------ |
| left | [DavStatus](davstatus.md) |
| right | [DavStatus](davstatus.md) |

**Returns:** `boolean`
true if two objects are equal.

___
<a id="unequality"></a>

### `<Static>` Unequality

▸ **Unequality**(left: *[DavStatus](davstatus.md)*, right: *[DavStatus](davstatus.md)*): `boolean`

*Defined in DavStatus.ts:148*

Unequality operator.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| left | [DavStatus](davstatus.md) |  Left operand. |
| right | [DavStatus](davstatus.md) |  Right operand. |

**Returns:** `boolean`
@c  true if two objects are not equal.

___

