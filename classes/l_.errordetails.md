[ithit.webdav.server](../wiki) > [L:](l_) > [ErrorDetails](l_.errordetails)

# Class: ErrorDetails

Describes detail that can be passed to [DavException](l_.davexception) .

## Hierarchy

**ErrorDetails**

## Implements

* `IEquatable`<[ErrorDetails](l_.errordetails)>

## Index

### Constructors

* [constructor](l_.errordetails#constructor)

### Properties

* [Name](l_.errordetails#name)
* [Namespace](l_.errordetails#namespace)
* [CANNOT_COPY_HISTORY](l_.errordetails#cannot_copy_history)
* [CANNOT_MODIFY_PROTECTED_PROPERTY](l_.errordetails#cannot_modify_protected_property)
* [CANNOT_MODIFY_VERSION](l_.errordetails#cannot_modify_version)
* [CANNOT_MODIFY_VERSION_CONTROLLED_CONTENT](l_.errordetails#cannot_modify_version_controlled_content)
* [CANNOT_MODIFY_VERSION_CONTROLLED_PROPERTY](l_.errordetails#cannot_modify_version_controlled_property)
* [CANNOT_RENAME_HISTORY](l_.errordetails#cannot_rename_history)
* [CANNOT_RENAME_VERSION](l_.errordetails#cannot_rename_version)
* [LOCK_TOKEN_MATCHES_REQUEST_URI](l_.errordetails#lock_token_matches_request_uri)
* [LOCK_TOKEN_SUBMITTED](l_.errordetails#lock_token_submitted)
* [MUST_BE_CHECKED_IN](l_.errordetails#must_be_checked_in)
* [MUST_BE_CHECKED_OUT](l_.errordetails#must_be_checked_out)
* [MUST_BE_CHECKED_OUT_VERSION_CONTROLLED_RESOURCE](l_.errordetails#must_be_checked_out_version_controlled_resource)
* [NO_CONFLICTING_LOCK](l_.errordetails#no_conflicting_lock)
* [NO_EXTERNAL_ENTITIES](l_.errordetails#no_external_entities)
* [NO_VERSION_DELETE](l_.errordetails#no_version_delete)
* [NUMBER_OF_MATCHES_WITHIN_LIMITS](l_.errordetails#number_of_matches_within_limits)
* [PRESERVED_LIVE_PROPERTIES](l_.errordetails#preserved_live_properties)
* [PROPFIND_FINITE_DEPTH](l_.errordetails#propfind_finite_depth)
* [SUPPORTED_LIVE_PROPERTY](l_.errordetails#supported_live_property)
* [SUPPORTED_REPORT](l_.errordetails#supported_report)
* [VERSION_HISTORY_IS_TREE](l_.errordetails#version_history_is_tree)

### Methods

* [GetHashCode](l_.errordetails#gethashcode)
* [equals](l_.errordetails#equals)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ErrorDetails**(namespace: *`string`*, name: *`string`*): [ErrorDetails](l_.errordetails)

*Defined in ErrorDetails.ts:128*

Initializes a new instance of the ErrorDetails struct.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| namespace | `string` |  Element namespace. |
| name | `string` |  Element name. |

**Returns:** [ErrorDetails](l_.errordetails)

___

## Properties

<a id="name"></a>

###  Name

**● Name**: *`string`*

*Defined in ErrorDetails.ts:144*

Gets element name.

___
<a id="namespace"></a>

###  Namespace

**● Namespace**: *`string`*

*Defined in ErrorDetails.ts:141*

Gets element namespace.

___
<a id="cannot_copy_history"></a>

### `<Static>` CANNOT_COPY_HISTORY

**● CANNOT_COPY_HISTORY**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-copy-history")

*Defined in ErrorDetails.ts:27*

If the request-URL identifies a version history, the request MUST fail. In order to create another version history whose versions have the same content and dead properties, the appropriate sequence of VERSION-CONTROL, CHECKOUT, PUT, PROPPATCH, and CHECKIN requests must be made

___
<a id="cannot_modify_protected_property"></a>

### `<Static>` CANNOT_MODIFY_PROTECTED_PROPERTY

**● CANNOT_MODIFY_PROTECTED_PROPERTY**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-modify-protected-property")

*Defined in ErrorDetails.ts:76*

The client attempted to set a protected property in a PROPPATCH (such as DAV:getetag).

___
<a id="cannot_modify_version"></a>

### `<Static>` CANNOT_MODIFY_VERSION

**● CANNOT_MODIFY_VERSION**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-modify-version")

*Defined in ErrorDetails.ts:61*

If the request-URL identifies a version, the request MUST fail.

___
<a id="cannot_modify_version_controlled_content"></a>

### `<Static>` CANNOT_MODIFY_VERSION_CONTROLLED_CONTENT

**● CANNOT_MODIFY_VERSION_CONTROLLED_CONTENT**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-modify-version-controlled-content")

*Defined in ErrorDetails.ts:48*

If the request-URL identifies a resource with a DAV:checked-in property, the request MUST fail unless DAV:auto-version semantics will automatically check out the resource.

___
<a id="cannot_modify_version_controlled_property"></a>

### `<Static>` CANNOT_MODIFY_VERSION_CONTROLLED_PROPERTY

**● CANNOT_MODIFY_VERSION_CONTROLLED_PROPERTY**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-modify-version-controlled-property")

*Defined in ErrorDetails.ts:51*

If the request attempts to modify a dead property, same semantics as PUT

___
<a id="cannot_rename_history"></a>

### `<Static>` CANNOT_RENAME_HISTORY

**● CANNOT_RENAME_HISTORY**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-rename-history")

*Defined in ErrorDetails.ts:18*

If the request-URL identifies a version history, the request MUST fail.

___
<a id="cannot_rename_version"></a>

### `<Static>` CANNOT_RENAME_VERSION

**● CANNOT_RENAME_VERSION**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "cannot-rename-version")

*Defined in ErrorDetails.ts:64*

If the request-URL identifies a version, the request MUST fail.

___
<a id="lock_token_matches_request_uri"></a>

### `<Static>` LOCK_TOKEN_MATCHES_REQUEST_URI

**● LOCK_TOKEN_MATCHES_REQUEST_URI**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "lock-token-matches-request-uri")

*Defined in ErrorDetails.ts:115*

A request may include a Lock-Token header to identify a lock for the UNLOCK method. However, if the Request-URI does not fall within the scope of the lock identified by the token, the server SHOULD use this error. The lock may have a scope that does not include the Request-URI, or the lock could have disappeared, or the token may be invalid.

___
<a id="lock_token_submitted"></a>

### `<Static>` LOCK_TOKEN_SUBMITTED

**● LOCK_TOKEN_SUBMITTED**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "lock-token-submitted")

*Defined in ErrorDetails.ts:106*

The request could not succeed because a lock token should have been submitted. This element, if present, MUST contain at least one URL of a locked resource that prevented the request. In cases of MOVE, COPY, and DELETE where collection locks are involved, it can be difficult for the client to find out which locked resource made the request fail -- but the server is only responsible for returning one such locked resource. The server MAY return every locked resource that prevented the request from succeeding if it knows them all.

___
<a id="must_be_checked_in"></a>

### `<Static>` MUST_BE_CHECKED_IN

**● MUST_BE_CHECKED_IN**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "must-be-checked-in")

*Defined in ErrorDetails.ts:10*

If a version-controlled resource is being checked out, it MUST have a DAV:checked-in property

___
<a id="must_be_checked_out"></a>

### `<Static>` MUST_BE_CHECKED_OUT

**● MUST_BE_CHECKED_OUT**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "must-be-checked-out")

*Defined in ErrorDetails.ts:15*

If a version-controlled resource is being checked out, it MUST have a DAV:checked-out property

___
<a id="must_be_checked_out_version_controlled_resource"></a>

### `<Static>` MUST_BE_CHECKED_OUT_VERSION_CONTROLLED_RESOURCE

**● MUST_BE_CHECKED_OUT_VERSION_CONTROLLED_RESOURCE**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "must-be-checked-out-version-controlled-resource")

*Defined in ErrorDetails.ts:30*

The request-URL MUST identify a version-controlled resource with a DAV:checked-out property.

___
<a id="no_conflicting_lock"></a>

### `<Static>` NO_CONFLICTING_LOCK

**● NO_CONFLICTING_LOCK**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "no-conflicting-lock")

*Defined in ErrorDetails.ts:96*

A LOCK request failed due the presence of an already existing conflicting lock. Note that a lock can be in conflict although the resource to which the request was directed is only indirectly locked. In this case, the precondition code can be used to inform the client about the resource that is the root of the conflicting lock, avoiding a separate lookup of the "lockdiscovery" property.

___
<a id="no_external_entities"></a>

### `<Static>` NO_EXTERNAL_ENTITIES

**● NO_EXTERNAL_ENTITIES**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "no-external-entities")

*Defined in ErrorDetails.ts:121*

If the server rejects a client request because the request body contains an external entity, the server SHOULD use this error.

___
<a id="no_version_delete"></a>

### `<Static>` NO_VERSION_DELETE

**● NO_VERSION_DELETE**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "no-version-delete")

*Defined in ErrorDetails.ts:67*

A server MAY fail an attempt to DELETE a version.

___
<a id="number_of_matches_within_limits"></a>

### `<Static>` NUMBER_OF_MATCHES_WITHIN_LIMITS

**● NUMBER_OF_MATCHES_WITHIN_LIMITS**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "number-of-matches-within-limits")

*Defined in ErrorDetails.ts:128*

The number of matching principals must fall within server-specific, predefined limits. For example, this condition might be triggered if a search specification would cause the return of an extremely large number of responses.

___
<a id="preserved_live_properties"></a>

### `<Static>` PRESERVED_LIVE_PROPERTIES

**● PRESERVED_LIVE_PROPERTIES**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "preserved-live-properties")

*Defined in ErrorDetails.ts:87*

The server received an otherwise-valid MOVE or COPY request, but cannot maintain the live properties with the same behavior at the destination. It may be that the server only supports some live properties in some parts of the repository, or simply has an internal error.

___
<a id="propfind_finite_depth"></a>

### `<Static>` PROPFIND_FINITE_DEPTH

**● PROPFIND_FINITE_DEPTH**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "propfind-finite-depth")

*Defined in ErrorDetails.ts:79*

This server does not allow infinite-depth PROPFIND requests on collections.

___
<a id="supported_live_property"></a>

### `<Static>` SUPPORTED_LIVE_PROPERTY

**● SUPPORTED_LIVE_PROPERTY**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "supported-live-property")

*Defined in ErrorDetails.ts:58*

If the request attempts to access a property defined by this document, the semantics of that property MUST be supported by the server.

___
<a id="supported_report"></a>

### `<Static>` SUPPORTED_REPORT

**● SUPPORTED_REPORT**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "supported-report")

*Defined in ErrorDetails.ts:73*

The specified report MUST be supported by the resource identified by the request-URL.

___
<a id="version_history_is_tree"></a>

### `<Static>` VERSION_HISTORY_IS_TREE

**● VERSION_HISTORY_IS_TREE**: *[ErrorDetails](l_.errordetails)* =  new ErrorDetails(DAV, "version-history-is-tree")

*Defined in ErrorDetails.ts:40*

If the request-URL identifies a checked-out version-controlled resource that will be automatically checked in when the lock is removed, then the versions identified by the DAV:predecessor-set of the checked-out resource MUST be descendants of the root version of the version history for the DAV:checked-out version.

___

## Methods

<a id="gethashcode"></a>

###  GetHashCode

▸ **GetHashCode**(): `number`

*Defined in ErrorDetails.ts:161*

Returns the hash code for this instance.
*__filterpriority__*: 2

**Returns:** `number`

A 32-bit signed integer that is the hash code for this instance.

___
<a id="equals"></a>

###  equals

▸ **equals**(other: *[ErrorDetails](l_.errordetails)*): `boolean`

*Defined in ErrorDetails.ts:151*

Indicates whether the current object is equal to another object of the same type.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| other | [ErrorDetails](l_.errordetails) |  An object to compare with this object. |

**Returns:** `boolean`
true if the current object is equal to the @paramref other  parameter; otherwise, false.

___

