[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [DavStatus](ITHit.WebDAV.Server.DavStatus)

# Class: DavStatus

Represents HTTP status code with description.

#####

## Hierarchy

**DavStatus**

## Index

### Properties

* [code](ITHit.WebDAV.Server.DavStatus#code)
* [description](ITHit.WebDAV.Server.DavStatus#description)
* [httpString](ITHit.WebDAV.Server.DavStatus#httpstring)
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

### Methods

* [equals](ITHit.WebDAV.Server.DavStatus#equals)
* [getHashCode](ITHit.WebDAV.Server.DavStatus#gethashcode)

---

## Properties

<a id="code"></a>

###  code

**● code**: *`number`*

*Defined in DavStatus.d.ts:133*

HTTP status code.

#####

___
<a id="description"></a>

###  description

**● description**: *`string`*

*Defined in DavStatus.d.ts:138*

Status description.

#####

___
<a id="httpstring"></a>

###  httpString

**● httpString**: *`string`*

*Defined in DavStatus.d.ts:143*

Formats status as HTTP string.

#####

___
<a id="bad_request"></a>

### `<Static>` BAD_REQUEST

**● BAD_REQUEST**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:69*

The request could not be understood by the server due to malformed syntax.

#####

___
<a id="conflict"></a>

### `<Static>` CONFLICT

**● CONFLICT**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:22*

The request could not be completed due to a conflict with the current state of the resource.

#####

___
<a id="created"></a>

### `<Static>` CREATED

**● CREATED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:27*

The request has been fulfilled and resulted in a new resource being created.

#####

___
<a id="failed_dependency"></a>

### `<Static>` FAILED_DEPENDENCY

**● FAILED_DEPENDENCY**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:36*

This status code means that the method could not be performed on the resource because the requested action depended on another action and that action failed. For example, if a command in a PROPPATCH method fails, then, at minimum, the rest of the commands will also fail with 424 (Failed Dependency).

#####

___
<a id="forbidden"></a>

### `<Static>` FORBIDDEN

**● FORBIDDEN**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:96*

The server understood the request, but is refusing to fulfill it.

#####

___
<a id="found"></a>

### `<Static>` FOUND

**● FOUND**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:121*

The requested resource resides temporarily under a different URI.

#####

___
<a id="insufficient_storage"></a>

### `<Static>` INSUFFICIENT_STORAGE

**● INSUFFICIENT_STORAGE**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:128*

The 507 (Insufficient Storage) status code means the method could not be performed on the resource because the server is unable to store the representation needed to successfully complete the request.

#####

___
<a id="internal_error"></a>

### `<Static>` INTERNAL_ERROR

**● INTERNAL_ERROR**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:64*

The server encountered an unexpected condition which prevented it from fulfilling the request.

#####

___
<a id="locked"></a>

### `<Static>` LOCKED

**● LOCKED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:42*

This status code means the source or destination resource of a method is locked.

#####

___
<a id="moved_permanently"></a>

### `<Static>` MOVED_PERMANENTLY

**● MOVED_PERMANENTLY**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:116*

The requested resource resides permanently under a different URI.

#####
*__description__*:   
The requested resource has been assigned a new permanent URI and any future references to this resource SHOULD use one of the returned URIs. Clients with link editing capabilities ought to automatically re-link references to the Request-URI to one or more of the new references returned by the server, where possible. This response is cacheable unless indicated otherwise.

___
<a id="multistatus"></a>

### `<Static>` MULTISTATUS

**● MULTISTATUS**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:75*

The 207 (Multi-Status) status code provides status for multiple independent operations.

#####

___
<a id="not_allowed"></a>

### `<Static>` NOT_ALLOWED

**● NOT_ALLOWED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:53*

The method specified in the Request-Line is not allowed for the resource identified by the Request-URI.

#####

___
<a id="not_found"></a>

### `<Static>` NOT_FOUND

**● NOT_FOUND**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:80*

The server has not found anything matching the Request-URI.

#####

___
<a id="not_implemented"></a>

### `<Static>` NOT_IMPLEMENTED

**● NOT_IMPLEMENTED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:103*

The server does not support the functionality required to fulfill the request. This is the appropriate response when the server does not recognize the request method and is not capable of supporting it for any resource.

#####

___
<a id="not_modified"></a>

### `<Static>` NOT_MODIFIED

**● NOT_MODIFIED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:86*

If the client has performed a conditional GET request and access is allowed, but the document has not been modified, the server SHOULD respond with this status code.

#####

___
<a id="no_content"></a>

### `<Static>` NO_CONTENT

**● NO_CONTENT**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:48*

The server has fulfilled the request but does not need to return an entity-body, and might want to return updated metainformation.

#####

___
<a id="ok"></a>

### `<Static>` OK

**● OK**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:12*

Successful result.

#####

___
<a id="partial_content"></a>

### `<Static>` PARTIAL_CONTENT

**● PARTIAL_CONTENT**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:91*

The server has fulfilled the partial GET request for the resource.

#####

___
<a id="precondition_failed"></a>

### `<Static>` PRECONDITION_FAILED

**● PRECONDITION_FAILED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:59*

The precondition given in one or more of the request-header fields evaluated to false when it was tested on the server.

#####

___
<a id="unauthorized"></a>

### `<Static>` UNAUTHORIZED

**● UNAUTHORIZED**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:17*

The request requires user authentication.

#####

___
<a id="unsupported_media_type"></a>

### `<Static>` UNSUPPORTED_MEDIA_TYPE

**● UNSUPPORTED_MEDIA_TYPE**: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*

*Defined in DavStatus.d.ts:109*

The server is refusing to service the request because the entity of the request is in a format not supported by the requested resource for the requested method.

#####

___

## Methods

<a id="equals"></a>

###  equals

▸ **equals**(other: *[DavStatus](ITHit.WebDAV.Server.DavStatus)*): `boolean`

▸ **equals**(obj: *`any`*): `boolean`

*Defined in DavStatus.d.ts:151*

Indicates whether the current object is equal to another object of the same type.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| other | [DavStatus](ITHit.WebDAV.Server.DavStatus) |  An object to compare with this object. |

**Returns:** `boolean`
true if the current object is equal to the <paramref name="other" /> parameter; otherwise, false.

*Defined in DavStatus.d.ts:159*

Indicates whether this instance and a specified object are equal.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `any` |  Another object to compare to. |

**Returns:** `boolean`
true if <paramref name="obj" /> and this instance are the same type and represent the same value; otherwise, false.

___
<a id="gethashcode"></a>

###  getHashCode

▸ **getHashCode**(): `number`

*Defined in DavStatus.d.ts:166*

Returns the hash code for this instance.

#####

**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___

