[ithit.webdav.server](Home) > [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)

# Class: ErrorDetails


Describes detail that can be passed to [DavException](ITHit.WebDAV.Server.DavException).

## Hierarchy

**ErrorDetails**

## Implements

* [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)

## Implemented by

* [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.ErrorDetails#constructor)

### Properties

* [name](ITHit.WebDAV.Server.ErrorDetails#name)
* [namespace](ITHit.WebDAV.Server.ErrorDetails#namespace)
* [CANNOT_COPY_HISTORY](ITHit.WebDAV.Server.ErrorDetails#cannot_copy_history)
* [CANNOT_MODIFY_PROTECTED_PROPERTY](ITHit.WebDAV.Server.ErrorDetails#cannot_modify_protected_property)
* [CANNOT_MODIFY_VERSION](ITHit.WebDAV.Server.ErrorDetails#cannot_modify_version)
* [CANNOT_MODIFY_VERSION_CONTROLLED_CONTENT](ITHit.WebDAV.Server.ErrorDetails#cannot_modify_version_controlled_content)
* [CANNOT_MODIFY_VERSION_CONTROLLED_PROPERTY](ITHit.WebDAV.Server.ErrorDetails#cannot_modify_version_controlled_property)
* [CANNOT_RENAME_HISTORY](ITHit.WebDAV.Server.ErrorDetails#cannot_rename_history)
* [CANNOT_RENAME_VERSION](ITHit.WebDAV.Server.ErrorDetails#cannot_rename_version)
* [LOCK_TOKEN_MATCHES_REQUEST_URI](ITHit.WebDAV.Server.ErrorDetails#lock_token_matches_request_uri)
* [LOCK_TOKEN_SUBMITTED](ITHit.WebDAV.Server.ErrorDetails#lock_token_submitted)
* [MUST_BE_CHECKED_IN](ITHit.WebDAV.Server.ErrorDetails#must_be_checked_in)
* [MUST_BE_CHECKED_OUT](ITHit.WebDAV.Server.ErrorDetails#must_be_checked_out)
* [MUST_BE_CHECKED_OUT_VERSION_CONTROLLED_RESOURCE](ITHit.WebDAV.Server.ErrorDetails#must_be_checked_out_version_controlled_resource)
* [NO_CONFLICTING_LOCK](ITHit.WebDAV.Server.ErrorDetails#no_conflicting_lock)
* [NO_EXTERNAL_ENTITIES](ITHit.WebDAV.Server.ErrorDetails#no_external_entities)
* [NO_VERSION_DELETE](ITHit.WebDAV.Server.ErrorDetails#no_version_delete)
* [NUMBER_OF_MATCHES_WITHIN_LIMITS](ITHit.WebDAV.Server.ErrorDetails#number_of_matches_within_limits)
* [PRESERVED_LIVE_PROPERTIES](ITHit.WebDAV.Server.ErrorDetails#preserved_live_properties)
* [PROPFIND_FINITE_DEPTH](ITHit.WebDAV.Server.ErrorDetails#propfind_finite_depth)
* [SUPPORTED_LIVE_PROPERTY](ITHit.WebDAV.Server.ErrorDetails#supported_live_property)
* [SUPPORTED_REPORT](ITHit.WebDAV.Server.ErrorDetails#supported_report)
* [VERSION_HISTORY_IS_TREE](ITHit.WebDAV.Server.ErrorDetails#version_history_is_tree)

### Methods

* [equals](ITHit.WebDAV.Server.ErrorDetails#equals)
* [getHashCode](ITHit.WebDAV.Server.ErrorDetails#gethashcode)
* [getHash](ITHit.WebDAV.Server.ErrorDetails#gethash)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ErrorDetails**(namespace: *`string`*, name: *`string`*): [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)

*Defined in ErrorDetails.ts:171*


Initializes a new instance of the ErrorDetails struct.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| namespace | `string` |  Element namespace. |
| name | `string` |  Element name. |

**Returns:** [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)

___

## Properties

<a id="name"></a>

###  name

**● name**: *`string`*

*Defined in ErrorDetails.ts:156*


Gets element name.


___
<a id="namespace"></a>

###  namespace

**● namespace**: *`string`*

*Defined in ErrorDetails.ts:151*


Gets element namespace.


___
<a id="cannot_copy_history"></a>

### `<Static>` CANNOT_COPY_HISTORY

**● CANNOT_COPY_HISTORY**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "cannot-copy-history")

*Defined in ErrorDetails.ts:28*


If the request-URL identifies a version history, the request MUST fail. In order to create another version history whose versions have the same content and dead properties, the appropriate sequence of VERSION-CONTROL, CHECKOUT, PUT, PROPPATCH, and CHECKIN requests must be made


___
<a id="cannot_modify_protected_property"></a>

### `<Static>` CANNOT_MODIFY_PROTECTED_PROPERTY

**● CANNOT_MODIFY_PROTECTED_PROPERTY**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "cannot-modify-protected-property")

*Defined in ErrorDetails.ts:92*


The client attempted to set a protected property in a PROPPATCH (such as DAV:getetag).


___
<a id="cannot_modify_version"></a>

### `<Static>` CANNOT_MODIFY_VERSION

**● CANNOT_MODIFY_VERSION**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "cannot-modify-version")

*Defined in ErrorDetails.ts:71*


If the request-URL identifies a version, the request MUST fail.


___
<a id="cannot_modify_version_controlled_content"></a>

### `<Static>` CANNOT_MODIFY_VERSION_CONTROLLED_CONTENT

**● CANNOT_MODIFY_VERSION_CONTROLLED_CONTENT**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* = 
        new ErrorDetails(DAV, "cannot-modify-version-controlled-content")

*Defined in ErrorDetails.ts:52*


If the request-URL identifies a resource with a DAV:checked-in property, the request MUST fail unless DAV:auto-version semantics will automatically check out the resource.


___
<a id="cannot_modify_version_controlled_property"></a>

### `<Static>` CANNOT_MODIFY_VERSION_CONTROLLED_PROPERTY

**● CANNOT_MODIFY_VERSION_CONTROLLED_PROPERTY**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* = 
        new ErrorDetails(DAV, "cannot-modify-version-controlled-property")

*Defined in ErrorDetails.ts:58*


If the request attempts to modify a dead property, same semantics as PUT


___
<a id="cannot_rename_history"></a>

### `<Static>` CANNOT_RENAME_HISTORY

**● CANNOT_RENAME_HISTORY**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "cannot-rename-history")

*Defined in ErrorDetails.ts:19*


If the request-URL identifies a version history, the request MUST fail.


___
<a id="cannot_rename_version"></a>

### `<Static>` CANNOT_RENAME_VERSION

**● CANNOT_RENAME_VERSION**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "cannot-rename-version")

*Defined in ErrorDetails.ts:76*


If the request-URL identifies a version, the request MUST fail.


___
<a id="lock_token_matches_request_uri"></a>

### `<Static>` LOCK_TOKEN_MATCHES_REQUEST_URI

**● LOCK_TOKEN_MATCHES_REQUEST_URI**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "lock-token-matches-request-uri")

*Defined in ErrorDetails.ts:133*


A request may include a Lock-Token header to identify a lock for the UNLOCK method. However, if the Request-URI does not fall within the scope of the lock identified by the token, the server SHOULD use this error. The lock may have a scope that does not include the Request-URI, or the lock could have disappeared, or the token may be invalid.


___
<a id="lock_token_submitted"></a>

### `<Static>` LOCK_TOKEN_SUBMITTED

**● LOCK_TOKEN_SUBMITTED**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "lock-token-submitted")

*Defined in ErrorDetails.ts:124*


The request could not succeed because a lock token should have been submitted. This element, if present, MUST contain at least one URL of a locked resource that prevented the request. In cases of MOVE, COPY, and DELETE where collection locks are involved, it can be difficult for the client to find out which locked resource made the request fail -- but the server is only responsible for returning one such locked resource. The server MAY return every locked resource that prevented the request from succeeding if it knows them all.


___
<a id="must_be_checked_in"></a>

### `<Static>` MUST_BE_CHECKED_IN

**● MUST_BE_CHECKED_IN**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "must-be-checked-in")

*Defined in ErrorDetails.ts:9*


If a version-controlled resource is being checked out, it MUST have a DAV:checked-in property


___
<a id="must_be_checked_out"></a>

### `<Static>` MUST_BE_CHECKED_OUT

**● MUST_BE_CHECKED_OUT**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "must-be-checked-out")

*Defined in ErrorDetails.ts:14*


If a version-controlled resource is being checked out, it MUST have a DAV:checked-out property


___
<a id="must_be_checked_out_version_controlled_resource"></a>

### `<Static>` MUST_BE_CHECKED_OUT_VERSION_CONTROLLED_RESOURCE

**● MUST_BE_CHECKED_OUT_VERSION_CONTROLLED_RESOURCE**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* = 
        new ErrorDetails(DAV, "must-be-checked-out-version-controlled-resource")

*Defined in ErrorDetails.ts:33*


The request-URL MUST identify a version-controlled resource with a DAV:checked-out property.


___
<a id="no_conflicting_lock"></a>

### `<Static>` NO_CONFLICTING_LOCK

**● NO_CONFLICTING_LOCK**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "no-conflicting-lock")

*Defined in ErrorDetails.ts:114*


A LOCK request failed due the presence of an already existing conflicting lock. Note that a lock can be in conflict although the resource to which the request was directed is only indirectly locked. In this case, the precondition code can be used to inform the client about the resource that is the root of the conflicting lock, avoiding a separate lookup of the "lockdiscovery" property.


___
<a id="no_external_entities"></a>

### `<Static>` NO_EXTERNAL_ENTITIES

**● NO_EXTERNAL_ENTITIES**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "no-external-entities")

*Defined in ErrorDetails.ts:139*


If the server rejects a client request because the request body contains an external entity, the server SHOULD use this error.


___
<a id="no_version_delete"></a>

### `<Static>` NO_VERSION_DELETE

**● NO_VERSION_DELETE**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "no-version-delete")

*Defined in ErrorDetails.ts:81*


A server MAY fail an attempt to DELETE a version.


___
<a id="number_of_matches_within_limits"></a>

### `<Static>` NUMBER_OF_MATCHES_WITHIN_LIMITS

**● NUMBER_OF_MATCHES_WITHIN_LIMITS**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "number-of-matches-within-limits")

*Defined in ErrorDetails.ts:146*


The number of matching principals must fall within server-specific, predefined limits. For example, this condition might be triggered if a search specification would cause the return of an extremely large number of responses.


___
<a id="preserved_live_properties"></a>

### `<Static>` PRESERVED_LIVE_PROPERTIES

**● PRESERVED_LIVE_PROPERTIES**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "preserved-live-properties")

*Defined in ErrorDetails.ts:105*


The server received an otherwise-valid MOVE or COPY request, but cannot maintain the live properties with the same behavior at the destination. It may be that the server only supports some live properties in some parts of the repository, or simply has an internal error.


___
<a id="propfind_finite_depth"></a>

### `<Static>` PROPFIND_FINITE_DEPTH

**● PROPFIND_FINITE_DEPTH**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "propfind-finite-depth")

*Defined in ErrorDetails.ts:97*


This server does not allow infinite-depth PROPFIND requests on collections.


___
<a id="supported_live_property"></a>

### `<Static>` SUPPORTED_LIVE_PROPERTY

**● SUPPORTED_LIVE_PROPERTY**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "supported-live-property")

*Defined in ErrorDetails.ts:66*


If the request attempts to access a property defined by this document, the semantics of that property MUST be supported by the server.


___
<a id="supported_report"></a>

### `<Static>` SUPPORTED_REPORT

**● SUPPORTED_REPORT**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "supported-report")

*Defined in ErrorDetails.ts:87*


The specified report MUST be supported by the resource identified by the request-URL.


___
<a id="version_history_is_tree"></a>

### `<Static>` VERSION_HISTORY_IS_TREE

**● VERSION_HISTORY_IS_TREE**: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)* =  new ErrorDetails(DAV, "version-history-is-tree")

*Defined in ErrorDetails.ts:44*


If the request-URL identifies a checked-out version-controlled resource that will be automatically checked in when the lock is removed, then the versions identified by the DAV:predecessor-set of the checked-out resource MUST be descendants of the root version of the version history for the DAV:checked-out version.


___

## Methods

<a id="equals"></a>

###  equals

▸ **equals**(other: *[ErrorDetails](ITHit.WebDAV.Server.ErrorDetails)*): `boolean`

*Defined in ErrorDetails.ts:188*


Indicates whether the current object is equal to another object of the same type.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| other | [ErrorDetails](ITHit.WebDAV.Server.ErrorDetails) |  An object to compare with this object. |

**Returns:** `boolean`
true if the current object is equal to the @paramref other  parameter; otherwise, false.

___
<a id="gethashcode"></a>

###  getHashCode

▸ **getHashCode**(): `number`

*Defined in ErrorDetails.ts:198*


Returns the hash code for this instance.


 
 *__filterpriority__*: 2
 



**Returns:** `number`

A 32-bit signed integer that is the hash code for this instance.

___
<a id="gethash"></a>

### `<Static>` getHash

▸ **getHash**(source: *`string`*): `number`

*Defined in ErrorDetails.ts:158*

**Parameters:**

| Name | Type |
| ------ | ------ |
| source | `string` |

**Returns:** `number`

___

