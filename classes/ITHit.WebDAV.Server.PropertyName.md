[ithit.webdav.server](Home) > [PropertyName](ITHit.WebDAV.Server.PropertyName)

# Class: PropertyName


Describes property name.

## Hierarchy

**PropertyName**

## Implements

* [PropertyName](ITHit.WebDAV.Server.PropertyName)

## Implemented by

* [PropertyName](ITHit.WebDAV.Server.PropertyName)

## Index

### Constructors

* [constructor](ITHit.WebDAV.Server.PropertyName#constructor)

### Properties

* [name](ITHit.WebDAV.Server.PropertyName#name)
* [namespace](ITHit.WebDAV.Server.PropertyName#namespace)
* [ACL](ITHit.WebDAV.Server.PropertyName#acl)
* [ACL_RESTRICTIONS](ITHit.WebDAV.Server.PropertyName#acl_restrictions)
* [ALTERNATE_URI_SET](ITHit.WebDAV.Server.PropertyName#alternate_uri_set)
* [AUTO_VERSION](ITHit.WebDAV.Server.PropertyName#auto_version)
* [COMMENT](ITHit.WebDAV.Server.PropertyName#comment)
* [CREATIONDATE](ITHit.WebDAV.Server.PropertyName#creationdate)
* [CREATOR_DISPLAYNAME](ITHit.WebDAV.Server.PropertyName#creator_displayname)
* [CURRENT_USER_PRINCIPAL](ITHit.WebDAV.Server.PropertyName#current_user_principal)
* [CURRENT_USER_PRIVILEGE_SET](ITHit.WebDAV.Server.PropertyName#current_user_privilege_set)
* [DISPLAYNAME](ITHit.WebDAV.Server.PropertyName#displayname)
* [GETCONTENTLANGUAGE](ITHit.WebDAV.Server.PropertyName#getcontentlanguage)
* [GETCONTENTLENGTH](ITHit.WebDAV.Server.PropertyName#getcontentlength)
* [GETCONTENTTYPE](ITHit.WebDAV.Server.PropertyName#getcontenttype)
* [GETCTAG](ITHit.WebDAV.Server.PropertyName#getctag)
* [GETETAG](ITHit.WebDAV.Server.PropertyName#getetag)
* [GETLASTMODIFIED](ITHit.WebDAV.Server.PropertyName#getlastmodified)
* [GROUP](ITHit.WebDAV.Server.PropertyName#group)
* [GROUP_MEMBERSHIP](ITHit.WebDAV.Server.PropertyName#group_membership)
* [GROUP_MEMBER_SET](ITHit.WebDAV.Server.PropertyName#group_member_set)
* [INHERITED_ACL_SET](ITHit.WebDAV.Server.PropertyName#inherited_acl_set)
* [LOCKDISCOVERY](ITHit.WebDAV.Server.PropertyName#lockdiscovery)
* [OWNER](ITHit.WebDAV.Server.PropertyName#owner)
* [PRINCIPAL_COLLECTION_SET](ITHit.WebDAV.Server.PropertyName#principal_collection_set)
* [PRINCIPAL_URL](ITHit.WebDAV.Server.PropertyName#principal_url)
* [QUOTA_AVAILABLE_BYTES](ITHit.WebDAV.Server.PropertyName#quota_available_bytes)
* [QUOTA_USED_BYTES](ITHit.WebDAV.Server.PropertyName#quota_used_bytes)
* [RESOURCE_TYPE](ITHit.WebDAV.Server.PropertyName#resource_type)
* [SUPPORTED_LOCK](ITHit.WebDAV.Server.PropertyName#supported_lock)
* [SUPPORTED_PRIVILEDGE_SET](ITHit.WebDAV.Server.PropertyName#supported_priviledge_set)
* [SUPPORTED_PRIVILEGE_SET](ITHit.WebDAV.Server.PropertyName#supported_privilege_set)
* [VERSION_HISTORY](ITHit.WebDAV.Server.PropertyName#version_history)
* [VERSION_NAME](ITHit.WebDAV.Server.PropertyName#version_name)
* [nsCalDav](ITHit.WebDAV.Server.PropertyName#nscaldav)
* [nsCalendarServer](ITHit.WebDAV.Server.PropertyName#nscalendarserver)
* [nsCardDav](ITHit.WebDAV.Server.PropertyName#nscarddav)
* [nsDav](ITHit.WebDAV.Server.PropertyName#nsdav)

### Methods

* [equals](ITHit.WebDAV.Server.PropertyName#equals)
* [getHashCode](ITHit.WebDAV.Server.PropertyName#gethashcode)
* [toString](ITHit.WebDAV.Server.PropertyName#tostring)
* [operator](ITHit.WebDAV.Server.PropertyName#operator)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyName**(name?: * `undefined` &#124; `string`*, propNamespace?: * `string` &#124; `null`*): [PropertyName](ITHit.WebDAV.Server.PropertyName)

*Defined in PropertyName.ts:235*


Initializes new instance.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` name |  `undefined` &#124; `string`|  Property local name. |
| `Optional` propNamespace |  `string` &#124; `null`|  Property namespace. |

**Returns:** [PropertyName](ITHit.WebDAV.Server.PropertyName)

___

## Properties

<a id="name"></a>

###  name

**● name**: *`string`*

*Defined in PropertyName.ts:225*


Property local name.


___
<a id="namespace"></a>

###  namespace

**● namespace**: *`string`*

*Defined in PropertyName.ts:220*


Property namespace.


___
<a id="acl"></a>

### `<Static>` ACL

**● ACL**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:28*


Refers to {@link IAclHierarchyItem.GetAcl} {@link IAclHierarchyItem.setAcl} .


___
<a id="acl_restrictions"></a>

### `<Static>` ACL_RESTRICTIONS

**● ACL_RESTRICTIONS**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:33*


Refers to {@link IAclHierarchyItem.getAclRestrictions} .


___
<a id="alternate_uri_set"></a>

### `<Static>` ALTERNATE_URI_SET

**● ALTERNATE_URI_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:38*


Is not supported.


___
<a id="auto_version"></a>

### `<Static>` AUTO_VERSION

**● AUTO_VERSION**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:172*


Refers to [IVersionableItem.getAutoVersion](ITHit.WebDAV.Server.DeltaV.IVersionableItem#getautoversion)


___
<a id="comment"></a>

### `<Static>` COMMENT

**● COMMENT**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:48*


Refers to [IDeltaVItem.getComment](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#getcomment) .


___
<a id="creationdate"></a>

### `<Static>` CREATIONDATE

**● CREATIONDATE**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:53*


Refers to [IHierarchyItem.created](ITHit.WebDAV.Server.IHierarchyItem#created) .


___
<a id="creator_displayname"></a>

### `<Static>` CREATOR_DISPLAYNAME

**● CREATOR_DISPLAYNAME**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:58*


Refers to [IDeltaVItem.getCreatorDisplayName](ITHit.WebDAV.Server.DeltaV.IDeltaVItem#getcreatordisplayname) .


___
<a id="current_user_principal"></a>

### `<Static>` CURRENT_USER_PRINCIPAL

**● CURRENT_USER_PRINCIPAL**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:205*


Refers to {@link IAclHierarchyItem.getCurrentUserPrincipal} .


___
<a id="current_user_privilege_set"></a>

### `<Static>` CURRENT_USER_PRIVILEGE_SET

**● CURRENT_USER_PRIVILEGE_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:63*


Refers to {@link IAclHierarchyItem.getCurrentUserPrivilegeSet} .


___
<a id="displayname"></a>

### `<Static>` DISPLAYNAME

**● DISPLAYNAME**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:68*


Not currently implemented.


___
<a id="getcontentlanguage"></a>

### `<Static>` GETCONTENTLANGUAGE

**● GETCONTENTLANGUAGE**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:73*


Not currently implemented.


___
<a id="getcontentlength"></a>

### `<Static>` GETCONTENTLENGTH

**● GETCONTENTLENGTH**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:78*


Refers to [IContent.contentLength](ITHit.WebDAV.Server.IContent#contentlength) .


___
<a id="getcontenttype"></a>

### `<Static>` GETCONTENTTYPE

**● GETCONTENTTYPE**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:83*


Refers to [IContent.contentType](ITHit.WebDAV.Server.IContent#contenttype) .


___
<a id="getctag"></a>

### `<Static>` GETCTAG

**● GETCTAG**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:153*

___
<a id="getetag"></a>

### `<Static>` GETETAG

**● GETETAG**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:43*


Refers to [IContent.etag](ITHit.WebDAV.Server.IContent#etag) .


___
<a id="getlastmodified"></a>

### `<Static>` GETLASTMODIFIED

**● GETLASTMODIFIED**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:88*


Refers to [IHierarchyItem.modified](ITHit.WebDAV.Server.IHierarchyItem#modified) .


___
<a id="group"></a>

### `<Static>` GROUP

**● GROUP**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:93*


Refers to {@link IAclHierarchyItem.getGroup} .


___
<a id="group_membership"></a>

### `<Static>` GROUP_MEMBERSHIP

**● GROUP_MEMBERSHIP**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:103*


Refers to {@link IPrincipal.getGroupMembership} .


___
<a id="group_member_set"></a>

### `<Static>` GROUP_MEMBER_SET

**● GROUP_MEMBER_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:98*


Refers to {@link IPrincipal.getGroupMembers} .


___
<a id="inherited_acl_set"></a>

### `<Static>` INHERITED_ACL_SET

**● INHERITED_ACL_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:108*


Refers to {@link IAclHierarchyItem.getInheritedAclSet} .


___
<a id="lockdiscovery"></a>

### `<Static>` LOCKDISCOVERY

**● LOCKDISCOVERY**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:113*


Refers to [ILock.getActiveLocks](ITHit.WebDAV.Server.Class2.ILock#getactivelocks) .


___
<a id="owner"></a>

### `<Static>` OWNER

**● OWNER**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:118*


Refers to {@link IAclHierarchyItem.getOwner} .


___
<a id="principal_collection_set"></a>

### `<Static>` PRINCIPAL_COLLECTION_SET

**● PRINCIPAL_COLLECTION_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:123*


Refers to {@link IAclHierarchyItem.getPrincipalCollectionSet} .


___
<a id="principal_url"></a>

### `<Static>` PRINCIPAL_URL

**● PRINCIPAL_URL**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:128*


Is not directly supported. Is the same as [IHierarchyItem.path](ITHit.WebDAV.Server.IHierarchyItem#path) .


___
<a id="quota_available_bytes"></a>

### `<Static>` QUOTA_AVAILABLE_BYTES

**● QUOTA_AVAILABLE_BYTES**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:215*


Refers to {@link IQuota.getAvailableBytes()} .


___
<a id="quota_used_bytes"></a>

### `<Static>` QUOTA_USED_BYTES

**● QUOTA_USED_BYTES**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:210*


Refers to {@link IQuota.getUsedBytes()} .


___
<a id="resource_type"></a>

### `<Static>` RESOURCE_TYPE

**● RESOURCE_TYPE**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)* =  new PropertyName(WebdavConstants.PropertyNames.RESOURCETYPE, PropertyName.nsDav)

*Defined in PropertyName.ts:17*

___
<a id="supported_lock"></a>

### `<Static>` SUPPORTED_LOCK

**● SUPPORTED_LOCK**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)* =  new PropertyName(WebdavConstants.PropertyNames.SUPPORTEDLOCK, PropertyName.nsDav)

*Defined in PropertyName.ts:18*

___
<a id="supported_priviledge_set"></a>

### `<Static>` SUPPORTED_PRIVILEDGE_SET

**● SUPPORTED_PRIVILEDGE_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:133*


Refers to {@link IAclHierarchyItem.getSupportedPrivilegeSet} .


___
<a id="supported_privilege_set"></a>

### `<Static>` SUPPORTED_PRIVILEGE_SET

**● SUPPORTED_PRIVILEGE_SET**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:200*


Refers to {@link IAclHierarchyItem.getSupportedPrivilegeSet}


___
<a id="version_history"></a>

### `<Static>` VERSION_HISTORY

**● VERSION_HISTORY**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:195*


Refers to [IVersionableItem.versionHistory](ITHit.WebDAV.Server.DeltaV.IVersionableItem#versionhistory)


___
<a id="version_name"></a>

### `<Static>` VERSION_NAME

**● VERSION_NAME**: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*

*Defined in PropertyName.ts:23*


Refers to [IVersion.versionName](ITHit.WebDAV.Server.DeltaV.IVersion#versionname) .


___
<a id="nscaldav"></a>

### `<Static>` nsCalDav

**● nsCalDav**: *`string`* =  WebdavConstants.Constants.CAL_DAV

*Defined in PropertyName.ts:14*

___
<a id="nscalendarserver"></a>

### `<Static>` nsCalendarServer

**● nsCalendarServer**: *`string`* =  Sharing.Constants.CalendarServer

*Defined in PropertyName.ts:15*

___
<a id="nscarddav"></a>

### `<Static>` nsCardDav

**● nsCardDav**: *`string`* =  WebdavConstants.Constants.CARD_DAV

*Defined in PropertyName.ts:16*

___
<a id="nsdav"></a>

### `<Static>` nsDav

**● nsDav**: *`string`* =  WebdavConstants.Constants.DAV

*Defined in PropertyName.ts:13*

___

## Methods

<a id="equals"></a>

###  equals

▸ **equals**(obj: *`object`*): `boolean`

*Defined in PropertyName.ts:258*


Determines if two property names are equal.


**Parameters:**

| Name | Type |
| ------ | ------ |
| obj | `object` |

**Returns:** `boolean`

___
<a id="gethashcode"></a>

###  getHashCode

▸ **getHashCode**(): `number`

*Defined in PropertyName.ts:270*


Returns the hash code for this instance.


**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___
<a id="tostring"></a>

###  toString

▸ **toString**(): `string`

*Defined in PropertyName.ts:251*


Returns property name as string.


**Returns:** `string`
String representation.

___
<a id="operator"></a>

### `<Static>` operator

▸ **operator**(name1: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*, name2: *[PropertyName](ITHit.WebDAV.Server.PropertyName)*): `boolean`

*Defined in PropertyName.ts:233*


Unequality operator.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| name1 | [PropertyName](ITHit.WebDAV.Server.PropertyName) |  First name. |
| name2 | [PropertyName](ITHit.WebDAV.Server.PropertyName) |  Second name. |

**Returns:** `boolean`
true if property names are not equal.

___

