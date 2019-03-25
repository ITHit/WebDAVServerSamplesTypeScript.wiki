[ithit.webdav.server](Home) > [DavStatus](ITHit.WebDAV.Server.DavStatus)

# Class: DavStatus


Represents HTTP status code with description.

## Hierarchy

**DavStatus**

## Implements

* [DavStatus](ITHit.WebDAV.Server.DavStatus)

## Implemented by

* [DavStatus](ITHit.WebDAV.Server.DavStatus)

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.DavStatus#constructor)

### Properties

* [code](ITHit.WebDAV.Server.DavStatus#code)
* [description](ITHit.WebDAV.Server.DavStatus#description)
* [BAD_REQUEST](ITHit.WebDAV.Server.DavStatus#bad_request)
* [CONFLICT](ITHit.WebDAV.Server.DavStatus#conflict)
* [CREATED](ITHit.WebDAV.Server.DavStatus#created)
* [FAILED_DEPENDENCY](ITHit.WebDAV.Server.DavStatus#failed_dependency)
* [FORBIDDEN](ITHit.WebDAV.Server.DavStatus#forbidden)
* [FOUND](ITHit.WebDAV.Server.DavStatus#found)
* [INSUFFICIENT_STORAGE](ITHit.WebDAV.Server.DavStatus#insufficient_storage)
* [INTERNAL_ERROR](ITHit.WebDAV.Server.DavStatus#internal_error)
* [LOCKED](ITHit.WebDAV.Server.DavStatus#locked)
* [MOVED_PERMANENTLY](ITHit.WebDAV.Server.DavStatus#moved_permanently)
* [MULTISTATUS](ITHit.WebDAV.Server.DavStatus#multistatus)
* [NOT_ALLOWED](ITHit.WebDAV.Server.DavStatus#not_allowed)
* [NOT_FOUND](ITHit.WebDAV.Server.DavStatus#not_found)
* [NOT_IMPLEMENTED](ITHit.WebDAV.Server.DavStatus#not_implemented)
* [NOT_MODIFIED](ITHit.WebDAV.Server.DavStatus#not_modified)
* [NO_CONTENT](ITHit.WebDAV.Server.DavStatus#no_content)
* [OK](ITHit.WebDAV.Server.DavStatus#ok)
* [PARTIAL_CONTENT](ITHit.WebDAV.Server.DavStatus#partial_content)
* [PRECONDITION_FAILED](ITHit.WebDAV.Server.DavStatus#precondition_failed)
* [UNAUTHORIZED](ITHit.WebDAV.Server.DavStatus#unauthorized)
* [UNSUPPORTED_MEDIA_TYPE](ITHit.WebDAV.Server.DavStatus#unsupported_media_type)

### Accessors

* [httpString](ITHit.WebDAV.Server.DavStatus#httpstring)

### Methods

* [GetHashCode](ITHit.WebDAV.Server.DavStatus#gethashcode)
* [equals](ITHit.WebDAV.Server.DavStatus#equals)
* [Equality](ITHit.WebDAV.Server.DavStatus#equality)
* [Unequality](ITHit.WebDAV.Server.DavStatus#unequality)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DavStatus**(code: *`number`*, description: *`string`*): [DavStatus](ITHit.WebDAV.Server.DavStatus)

*Defined in DavStatus.ts:168*


Initializes a new instance of the DavStatus struct.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| code | `number` |  HTTP status code. |
| description | `string` |  Status description. |

**Returns:** [DavStatus](ITHit.WebDAV.Server.DavStatus)

___

## Properties

<a id="code"></a>

###  code

**● code**: *`number`*

*Defined in DavStatus.ts:144*


HTTP status code.


___
<a id="description"></a>

###  description

**● description**: *`string`*

*Defined in DavStatus.ts:149*


Status description.


___
<a id="bad_request"></a>

### `<Static>` BAD_REQUEST

**● BAD_REQUEST**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(400, "Bad Request")

*Defined in DavStatus.ts:78*


The request could not be understood by the server due to malformed syntax.


___
<a id="conflict"></a>

### `<Static>` CONFLICT

**● CONFLICT**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(409, "Conflict")

*Defined in DavStatus.ts:31*


The request could not be completed due to a conflict with the current state of the resource.


___
<a id="created"></a>

### `<Static>` CREATED

**● CREATED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(201, "Created")

*Defined in DavStatus.ts:36*


The request has been fulfilled and resulted in a new resource being created.


___
<a id="failed_dependency"></a>

### `<Static>` FAILED_DEPENDENCY

**● FAILED_DEPENDENCY**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(424, "Failed Dependency")

*Defined in DavStatus.ts:45*


This status code means that the method could not be performed on the resource because the requested action depended on another action and that action failed. For example, if a command in a PROPPATCH method fails, then, at minimum, the rest of the commands will also fail with 424 (Failed Dependency).


___
<a id="forbidden"></a>

### `<Static>` FORBIDDEN

**● FORBIDDEN**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(403, "Forbidden")

*Defined in DavStatus.ts:105*


The server understood the request, but is refusing to fulfill it.


___
<a id="found"></a>

### `<Static>` FOUND

**● FOUND**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(302, "Found")

*Defined in DavStatus.ts:132*


The requested resource resides temporarily under a different URI.


___
<a id="insufficient_storage"></a>

### `<Static>` INSUFFICIENT_STORAGE

**● INSUFFICIENT_STORAGE**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(507, "Insufficient Storage")

*Defined in DavStatus.ts:139*


The 507 (Insufficient Storage) status code means the method could not be performed on the resource because the server is unable to store the representation needed to successfully complete the request.


___
<a id="internal_error"></a>

### `<Static>` INTERNAL_ERROR

**● INTERNAL_ERROR**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(500, "Internal server error")

*Defined in DavStatus.ts:73*


The server encountered an unexpected condition which prevented it from fulfilling the request.


___
<a id="locked"></a>

### `<Static>` LOCKED

**● LOCKED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(423, "Locked")

*Defined in DavStatus.ts:51*


This status code means the source or destination resource of a method is locked.


___
<a id="moved_permanently"></a>

### `<Static>` MOVED_PERMANENTLY

**● MOVED_PERMANENTLY**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(301, "Moved Permanently")

*Defined in DavStatus.ts:127*


The requested resource resides permanently under a different URI.



 *__remarks__*: 

The requested resource has been assigned a new permanent URI and any future references to this resource SHOULD use one of the returned URIs. Clients with link editing capabilities ought to automatically re-link references to the Request-URI to one or more of the new references returned by the server, where possible. This response is cacheable unless indicated otherwise.
 



___
<a id="multistatus"></a>

### `<Static>` MULTISTATUS

**● MULTISTATUS**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(207, "Multi-Status")

*Defined in DavStatus.ts:84*


The 207 (Multi-Status) status code provides status for multiple independent operations.


___
<a id="not_allowed"></a>

### `<Static>` NOT_ALLOWED

**● NOT_ALLOWED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(405, "Method Not Allowed")

*Defined in DavStatus.ts:62*


The method specified in the Request-Line is not allowed for the resource identified by the Request-URI.


___
<a id="not_found"></a>

### `<Static>` NOT_FOUND

**● NOT_FOUND**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(404, "Not Found")

*Defined in DavStatus.ts:89*


The server has not found anything matching the Request-URI.


___
<a id="not_implemented"></a>

### `<Static>` NOT_IMPLEMENTED

**● NOT_IMPLEMENTED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(501, "Not Implemented")

*Defined in DavStatus.ts:112*


The server does not support the functionality required to fulfill the request. This is the appropriate response when the server does not recognize the request method and is not capable of supporting it for any resource.


___
<a id="not_modified"></a>

### `<Static>` NOT_MODIFIED

**● NOT_MODIFIED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(304, "Not Modified")

*Defined in DavStatus.ts:95*


If the client has performed a conditional GET request and access is allowed, but the document has not been modified, the server SHOULD respond with this status code.


___
<a id="no_content"></a>

### `<Static>` NO_CONTENT

**● NO_CONTENT**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(204, "No Content")

*Defined in DavStatus.ts:57*


The server has fulfilled the request but does not need to return an entity-body, and might want to return updated metainformation.


___
<a id="ok"></a>

### `<Static>` OK

**● OK**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(200, "OK")

*Defined in DavStatus.ts:21*


Successful result.


___
<a id="partial_content"></a>

### `<Static>` PARTIAL_CONTENT

**● PARTIAL_CONTENT**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(206, "Partial Content")

*Defined in DavStatus.ts:100*


The server has fulfilled the partial GET request for the resource.


___
<a id="precondition_failed"></a>

### `<Static>` PRECONDITION_FAILED

**● PRECONDITION_FAILED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(412, "Precondition Failed")

*Defined in DavStatus.ts:68*


The precondition given in one or more of the request-header fields evaluated to false when it was tested on the server.


___
<a id="unauthorized"></a>

### `<Static>` UNAUTHORIZED

**● UNAUTHORIZED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(401, "Unauthorized")

*Defined in DavStatus.ts:26*


The request requires user authentication.


___
<a id="unsupported_media_type"></a>

### `<Static>` UNSUPPORTED_MEDIA_TYPE

**● UNSUPPORTED_MEDIA_TYPE**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)* =  new DavStatus(415, "Unsupported media type")

*Defined in DavStatus.ts:118*


The server is refusing to service the request because the entity of the request is in a format not supported by the requested resource for the requested method.


___

## Accessors

<a id="httpstring"></a>

###  httpString

**get httpString**(): `string`

*Defined in DavStatus.ts:14*


Formats status as HTTP string.


**Returns:** `string`

___

## Methods

<a id="gethashcode"></a>

###  GetHashCode

▸ **GetHashCode**(): `number`

*Defined in DavStatus.ts:202*


Returns the hash code for this instance.


**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___
<a id="equals"></a>

###  equals

▸ **equals**(obj: *`object`*): `boolean`

*Defined in DavStatus.ts:186*


Indicates whether this instance and a specified object are equal.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| obj | `object` |  Another object to compare to. |

**Returns:** `boolean`
true if obj and this instance are the same type and represent the same value; otherwise, false.

___
<a id="equality"></a>

### `<Static>` Equality

▸ **Equality**(left: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*, right: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): `boolean`

*Defined in DavStatus.ts:157*


Equality operator.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| left | [DavStatus](ITHit.WebDAV.Server.DavStatus) |  Left operand. |
| right | [DavStatus](ITHit.WebDAV.Server.DavStatus) |  Right operand. |

**Returns:** `boolean`
true if two objects are equal.

___
<a id="unequality"></a>

### `<Static>` Unequality

▸ **Unequality**(left: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*, right: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): `boolean`

*Defined in DavStatus.ts:166*


Unequality operator.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| left | [DavStatus](ITHit.WebDAV.Server.DavStatus) |  Left operand. |
| right | [DavStatus](ITHit.WebDAV.Server.DavStatus) |  Right operand. |

**Returns:** `boolean`

___

