[ithit.webdav.server](../wiki) > [DavStatus](davstatus)

# Class: DavStatus

Represents HTTP status code with description.

## Hierarchy

**DavStatus**

## Implements

* `IEquatable`<[DavStatus](davstatus)>

## Index

### Constructors

* [constructor](davstatus#constructor)

### Properties

* [Code](davstatus#code)
* [Description](davstatus#description)
* [BAD_REQUEST](davstatus#bad_request)
* [CONFLICT](davstatus#conflict)
* [CREATED](davstatus#created)
* [FAILED_DEPENDENCY](davstatus#failed_dependency)
* [FORBIDDEN](davstatus#forbidden)
* [FOUND](davstatus#found)
* [INSUFFICIENT_STORAGE](davstatus#insufficient_storage)
* [INTERNAL_ERROR](davstatus#internal_error)
* [LOCKED](davstatus#locked)
* [MOVED_PERMANENTLY](davstatus#moved_permanently)
* [MULTISTATUS](davstatus#multistatus)
* [NOT_ALLOWED](davstatus#not_allowed)
* [NOT_FOUND](davstatus#not_found)
* [NOT_IMPLEMENTED](davstatus#not_implemented)
* [NOT_MODIFIED](davstatus#not_modified)
* [NO_CONTENT](davstatus#no_content)
* [OK](davstatus#ok)
* [PARTIAL_CONTENT](davstatus#partial_content)
* [PRECONDITION_FAILED](davstatus#precondition_failed)
* [UNAUTHORIZED](davstatus#unauthorized)
* [UNSUPPORTED_MEDIA_TYPE](davstatus#unsupported_media_type)

### Accessors

* [HttpString](davstatus#httpstring)

### Methods

* [GetHashCode](davstatus#gethashcode)
* [equals](davstatus#equals)
* [Equality](davstatus#equality)
* [Unequality](davstatus#unequality)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavStatus**(code: *`number`*, description: *`string`*): [DavStatus](davstatus)

*Defined in [DavStatus.ts:119](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L119)*

Initializes a new instance of the DavStatus struct.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| code | `number` |  HTTP status code. |
| description | `string` |  Status description. |

**Returns:** [DavStatus](davstatus)

___

## Properties

<a id="code"></a>

###  Code

**● Code**: *`number`*

*Defined in [DavStatus.ts:111](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L111)*

HTTP status code.

___
<a id="description"></a>

###  Description

**● Description**: *`string`*

*Defined in [DavStatus.ts:114](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L114)*

Status description.

___
<a id="bad_request"></a>

### `<Static>` BAD_REQUEST

**● BAD_REQUEST**: *[DavStatus](davstatus)* =  new DavStatus(400, "Bad Request")

*Defined in [DavStatus.ts:58](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L58)*

The request could not be understood by the server due to malformed syntax.

___
<a id="conflict"></a>

### `<Static>` CONFLICT

**● CONFLICT**: *[DavStatus](davstatus)* =  new DavStatus(409, "Conflict")

*Defined in [DavStatus.ts:19](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L19)*

The request could not be completed due to a conflict with the current state of the resource.

___
<a id="created"></a>

### `<Static>` CREATED

**● CREATED**: *[DavStatus](davstatus)* =  new DavStatus(201, "Created")

*Defined in [DavStatus.ts:22](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L22)*

The request has been fulfilled and resulted in a new resource being created.

___
<a id="failed_dependency"></a>

### `<Static>` FAILED_DEPENDENCY

**● FAILED_DEPENDENCY**: *[DavStatus](davstatus)* =  new DavStatus(424, "Failed Dependency")

*Defined in [DavStatus.ts:31](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L31)*

This status code means that the method could not be performed on the resource because the requested action depended on another action and that action failed. For example, if a command in a PROPPATCH method fails, then, at minimum, the rest of the commands will also fail with 424 (Failed Dependency).

___
<a id="forbidden"></a>

### `<Static>` FORBIDDEN

**● FORBIDDEN**: *[DavStatus](davstatus)* =  new DavStatus(403, "Forbidden")

*Defined in [DavStatus.ts:79](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L79)*

The server understood the request, but is refusing to fulfill it.

___
<a id="found"></a>

### `<Static>` FOUND

**● FOUND**: *[DavStatus](davstatus)* =  new DavStatus(302, "Found")

*Defined in [DavStatus.ts:101](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L101)*

The requested resource resides temporarily under a different URI.

___
<a id="insufficient_storage"></a>

### `<Static>` INSUFFICIENT_STORAGE

**● INSUFFICIENT_STORAGE**: *[DavStatus](davstatus)* =  new DavStatus(507, "Insufficient Storage")

*Defined in [DavStatus.ts:108](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L108)*

The 507 (Insufficient Storage) status code means the method could not be performed on the resource because the server is unable to store the representation needed to successfully complete the request.

___
<a id="internal_error"></a>

### `<Static>` INTERNAL_ERROR

**● INTERNAL_ERROR**: *[DavStatus](davstatus)* =  new DavStatus(500, "Internal server error")

*Defined in [DavStatus.ts:55](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L55)*

The server encountered an unexpected condition which prevented it from fulfilling the request.

___
<a id="locked"></a>

### `<Static>` LOCKED

**● LOCKED**: *[DavStatus](davstatus)* =  new DavStatus(423, "Locked")

*Defined in [DavStatus.ts:37](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L37)*

This status code means the source or destination resource of a method is locked.

___
<a id="moved_permanently"></a>

### `<Static>` MOVED_PERMANENTLY

**● MOVED_PERMANENTLY**: *[DavStatus](davstatus)* =  new DavStatus(301, "Moved Permanently")

*Defined in [DavStatus.ts:98](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L98)*

The requested resource resides permanently under a different URI.
*__remarks__*: The requested resource has been assigned a new permanent URI and any future references to this resource SHOULD use one of the returned URIs. Clients with link editing capabilities ought to automatically re-link references to the Request-URI to one or more of the new references returned by the server, where possible. This response is cacheable unless indicated otherwise.

___
<a id="multistatus"></a>

### `<Static>` MULTISTATUS

**● MULTISTATUS**: *[DavStatus](davstatus)* =  new DavStatus(207, "Multi-Status")

*Defined in [DavStatus.ts:64](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L64)*

The 207 (Multi-Status) status code provides status for multiple independent operations.

___
<a id="not_allowed"></a>

### `<Static>` NOT_ALLOWED

**● NOT_ALLOWED**: *[DavStatus](davstatus)* =  new DavStatus(405, "Method Not Allowed")

*Defined in [DavStatus.ts:46](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L46)*

The method specified in the Request-Line is not allowed for the resource identified by the Request-URI.

___
<a id="not_found"></a>

### `<Static>` NOT_FOUND

**● NOT_FOUND**: *[DavStatus](davstatus)* =  new DavStatus(404, "Not Found")

*Defined in [DavStatus.ts:67](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L67)*

The server has not found anything matching the Request-URI.

___
<a id="not_implemented"></a>

### `<Static>` NOT_IMPLEMENTED

**● NOT_IMPLEMENTED**: *[DavStatus](davstatus)* =  new DavStatus(501, "Not Implemented")

*Defined in [DavStatus.ts:86](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L86)*

The server does not support the functionality required to fulfill the request. This is the appropriate response when the server does not recognize the request method and is not capable of supporting it for any resource.

___
<a id="not_modified"></a>

### `<Static>` NOT_MODIFIED

**● NOT_MODIFIED**: *[DavStatus](davstatus)* =  new DavStatus(304, "Not Modified")

*Defined in [DavStatus.ts:73](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L73)*

If the client has performed a conditional GET request and access is allowed, but the document has not been modified, the server SHOULD respond with this status code.

___
<a id="no_content"></a>

### `<Static>` NO_CONTENT

**● NO_CONTENT**: *[DavStatus](davstatus)* =  new DavStatus(204, "No Content")

*Defined in [DavStatus.ts:43](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L43)*

The server has fulfilled the request but does not need to return an entity-body, and might want to return updated metainformation.

___
<a id="ok"></a>

### `<Static>` OK

**● OK**: *[DavStatus](davstatus)* =  new DavStatus(200, "OK")

*Defined in [DavStatus.ts:13](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L13)*

Successful result.

___
<a id="partial_content"></a>

### `<Static>` PARTIAL_CONTENT

**● PARTIAL_CONTENT**: *[DavStatus](davstatus)* =  new DavStatus(206, "Partial Content")

*Defined in [DavStatus.ts:76](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L76)*

The server has fulfilled the partial GET request for the resource.

___
<a id="precondition_failed"></a>

### `<Static>` PRECONDITION_FAILED

**● PRECONDITION_FAILED**: *[DavStatus](davstatus)* =  new DavStatus(412, "Precondition Failed")

*Defined in [DavStatus.ts:52](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L52)*

The precondition given in one or more of the request-header fields evaluated to false when it was tested on the server.

___
<a id="unauthorized"></a>

### `<Static>` UNAUTHORIZED

**● UNAUTHORIZED**: *[DavStatus](davstatus)* =  new DavStatus(401, "Unauthorized")

*Defined in [DavStatus.ts:16](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L16)*

The request requires user authentication.

___
<a id="unsupported_media_type"></a>

### `<Static>` UNSUPPORTED_MEDIA_TYPE

**● UNSUPPORTED_MEDIA_TYPE**: *[DavStatus](davstatus)* =  new DavStatus(415, "Unsupported media type")

*Defined in [DavStatus.ts:92](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L92)*

The server is refusing to service the request because the entity of the request is in a format not supported by the requested resource for the requested method.

___

## Accessors

<a id="httpstring"></a>

###  HttpString

getHttpString(): `string`

*Defined in [DavStatus.ts:117](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L117)*

Formats status as HTTP string.

**Returns:** `string`

___

## Methods

<a id="gethashcode"></a>

###  GetHashCode

▸ **GetHashCode**(): `number`

*Defined in [DavStatus.ts:173](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L173)*

Returns the hash code for this instance.

**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___
<a id="equals"></a>

###  equals

▸ **equals**(obj: *`Object`*): `boolean`

*Defined in [DavStatus.ts:157](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L157)*

Indicates whether this instance and a specified object are equal.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `Object` |  Another object to compare to. |

**Returns:** `boolean`
true if obj and this instance are the same type and represent the same value; otherwise, false.

___
<a id="equality"></a>

### `<Static>` Equality

▸ **Equality**(left: *[DavStatus](davstatus)*, right: *[DavStatus](davstatus)*): `boolean`

*Defined in [DavStatus.ts:138](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L138)*

Equality operator.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| left | [DavStatus](davstatus) |  Left operand. |
| right | [DavStatus](davstatus) |  Right operand. |

**Returns:** `boolean`
true if two objects are equal.

___
<a id="unequality"></a>

### `<Static>` Unequality

▸ **Unequality**(left: *[DavStatus](davstatus)*, right: *[DavStatus](davstatus)*): `boolean`

*Defined in [DavStatus.ts:148](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/DavStatus.ts#L148)*

Unequality operator.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| left | [DavStatus](davstatus) |  Left operand. |
| right | [DavStatus](davstatus) |  Right operand. |

**Returns:** `boolean`
@c  true if two objects are not equal.

___

