[ithit.webdav.server](../README.md) > [PropertyName](../classes/propertyname.md)

# Class: PropertyName

Describes property name.

## Hierarchy

**PropertyName**

## Implements

* `IEquatable`<[PropertyName](propertyname.md)>

## Index

### Constructors

* [constructor](propertyname.md#constructor)

### Properties

* [Name](propertyname.md#name)
* [Namespace](propertyname.md#namespace)
* [AUTO_VERSION](propertyname.md#auto_version)
* [CREATOR_DISPLAYNAME](propertyname.md#creator_displayname)
* [CURRENT_USER_PRINCIPAL](propertyname.md#current_user_principal)
* [CURRENT_USER_PRIVILEGE_SET](propertyname.md#current_user_privilege_set)
* [DISPLAYNAME](propertyname.md#displayname)
* [GETCONTENTLANGUAGE](propertyname.md#getcontentlanguage)
* [GETCONTENTLENGTH](propertyname.md#getcontentlength)
* [GETCONTENTTYPE](propertyname.md#getcontenttype)
* [GETCTAG](propertyname.md#getctag)
* [GETLASTMODIFIED](propertyname.md#getlastmodified)
* [GROUP](propertyname.md#group)
* [GROUP_MEMBERSHIP](propertyname.md#group_membership)
* [GROUP_MEMBER_SET](propertyname.md#group_member_set)
* [INHERITED_ACL_SET](propertyname.md#inherited_acl_set)
* [LOCKDISCOVERY](propertyname.md#lockdiscovery)
* [OWNER](propertyname.md#owner)
* [PRINCIPAL_COLLECTION_SET](propertyname.md#principal_collection_set)
* [PRINCIPAL_URL](propertyname.md#principal_url)
* [QUOTA_AVAILABLE_BYTES](propertyname.md#quota_available_bytes)
* [QUOTA_USED_BYTES](propertyname.md#quota_used_bytes)
* [RESOURCE_TYPE](propertyname.md#resource_type)
* [SUPPORTED_LOCK](propertyname.md#supported_lock)
* [SUPPORTED_PRIVILEDGE_SET](propertyname.md#supported_priviledge_set)
* [SUPPORTED_PRIVILEGE_SET](propertyname.md#supported_privilege_set)
* [VERSION_HISTORY](propertyname.md#version_history)
* [nsCalDav](propertyname.md#nscaldav)
* [nsCalendarServer](propertyname.md#nscalendarserver)
* [nsCardDav](propertyname.md#nscarddav)
* [nsDav](propertyname.md#nsdav)
* [readonlyACL](propertyname.md#readonlyacl)
* [readonlyACL_RESTRICTIONS](propertyname.md#readonlyacl_restrictions)
* [readonlyALTERNATE_URI_SET](propertyname.md#readonlyalternate_uri_set)
* [readonlyCOMMENT](propertyname.md#readonlycomment)
* [readonlyCREATIONDATE](propertyname.md#readonlycreationdate)
* [readonlyGETETAG](propertyname.md#readonlygetetag)
* [readonlyVERSION_NAME](propertyname.md#readonlyversion_name)

### Methods

* [GetHashCode](propertyname.md#gethashcode)
* [ToString](propertyname.md#tostring)
* [equals](propertyname.md#equals)
* [Operator](propertyname.md#operator)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyName**(name?: * `undefined` &#124; `string`*, propNamespace?: * `undefined` &#124; `string`*): [PropertyName](propertyname.md)

*Defined in PropertyName.ts:208*

Initializes new instance.

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` name |  `undefined` &#124; `string`|
| `Optional` propNamespace |  `undefined` &#124; `string`|

**Returns:** [PropertyName](propertyname.md)

___

## Properties

<a id="name"></a>

###  Name

**● Name**: *`string`*

*Defined in PropertyName.ts:224*

Property local name.

___
<a id="namespace"></a>

###  Namespace

**● Namespace**: *`string`*

*Defined in PropertyName.ts:221*

Property namespace.

___
<a id="auto_version"></a>

### `<Static>` AUTO_VERSION

**● AUTO_VERSION**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:165*

Refers to @see IVersionableItemAsync.GetAutoVersionAsync

___
<a id="creator_displayname"></a>

### `<Static>` CREATOR_DISPLAYNAME

**● CREATOR_DISPLAYNAME**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:55*

Refers to @see IDeltaVItemAsync.GetCreatorDisplayNameAsync .

___
<a id="current_user_principal"></a>

### `<Static>` CURRENT_USER_PRINCIPAL

**● CURRENT_USER_PRINCIPAL**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:198*

Refers to @see IAclHierarchyItemAsync.GetCurrentUserPrincipalAsync .

___
<a id="current_user_privilege_set"></a>

### `<Static>` CURRENT_USER_PRIVILEGE_SET

**● CURRENT_USER_PRIVILEGE_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:60*

Refers to @see IAclHierarchyItemAsync.GetCurrentUserPrivilegeSetAsync .

___
<a id="displayname"></a>

### `<Static>` DISPLAYNAME

**● DISPLAYNAME**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:63*

Not currently implemented.

___
<a id="getcontentlanguage"></a>

### `<Static>` GETCONTENTLANGUAGE

**● GETCONTENTLANGUAGE**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:66*

Not currently implemented.

___
<a id="getcontentlength"></a>

### `<Static>` GETCONTENTLENGTH

**● GETCONTENTLENGTH**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:71*

Refers to @see IContentAsync.ContentLength .

___
<a id="getcontenttype"></a>

### `<Static>` GETCONTENTTYPE

**● GETCONTENTTYPE**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:76*

Refers to @see IContentAsync.ContentType .

___
<a id="getctag"></a>

### `<Static>` GETCTAG

**● GETCTAG**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:146*

___
<a id="getlastmodified"></a>

### `<Static>` GETLASTMODIFIED

**● GETLASTMODIFIED**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:81*

Refers to @see IHierarchyItemAsync.Modified .

___
<a id="group"></a>

### `<Static>` GROUP

**● GROUP**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:86*

Refers to @see IAclHierarchyItemAsync.GetGroupAsync .

___
<a id="group_membership"></a>

### `<Static>` GROUP_MEMBERSHIP

**● GROUP_MEMBERSHIP**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:96*

Refers to @see IPrincipalAsync.GetGroupMembershipAsync .

___
<a id="group_member_set"></a>

### `<Static>` GROUP_MEMBER_SET

**● GROUP_MEMBER_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:91*

Refers to @see IPrincipalAsync.GetGroupMembersAsync .

___
<a id="inherited_acl_set"></a>

### `<Static>` INHERITED_ACL_SET

**● INHERITED_ACL_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:101*

Refers to @see IAclHierarchyItemAsync.GetInheritedAclSetAsync .

___
<a id="lockdiscovery"></a>

### `<Static>` LOCKDISCOVERY

**● LOCKDISCOVERY**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:106*

Refers to @see ILockAsync.GetActiveLocksAsync .

___
<a id="owner"></a>

### `<Static>` OWNER

**● OWNER**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:111*

Refers to @see IAclHierarchyItemAsync.GetOwnerAsync .

___
<a id="principal_collection_set"></a>

### `<Static>` PRINCIPAL_COLLECTION_SET

**● PRINCIPAL_COLLECTION_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:116*

Refers to @see IAclHierarchyItemAsync.GetPrincipalCollectionSetAsync .

___
<a id="principal_url"></a>

### `<Static>` PRINCIPAL_URL

**● PRINCIPAL_URL**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:121*

Is not directly supported. Is the same as @see IHierarchyItemAsync.Path .

___
<a id="quota_available_bytes"></a>

### `<Static>` QUOTA_AVAILABLE_BYTES

**● QUOTA_AVAILABLE_BYTES**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:208*

Refers to @see IQuotaAsync.GetAvailableBytesAsync() .

___
<a id="quota_used_bytes"></a>

### `<Static>` QUOTA_USED_BYTES

**● QUOTA_USED_BYTES**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:203*

Refers to @see IQuotaAsync.GetUsedBytesAsync() .

___
<a id="resource_type"></a>

### `<Static>` RESOURCE_TYPE

**● RESOURCE_TYPE**: *[PropertyName](propertyname.md)* =  new PropertyName(WebdavConstants.PropertyNames.RESOURCETYPE, PropertyName.nsDav)

*Defined in PropertyName.ts:16*

___
<a id="supported_lock"></a>

### `<Static>` SUPPORTED_LOCK

**● SUPPORTED_LOCK**: *[PropertyName](propertyname.md)* =  new PropertyName(WebdavConstants.PropertyNames.SUPPORTEDLOCK, PropertyName.nsDav)

*Defined in PropertyName.ts:17*

___
<a id="supported_priviledge_set"></a>

### `<Static>` SUPPORTED_PRIVILEDGE_SET

**● SUPPORTED_PRIVILEDGE_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:126*

Refers to @see IAclHierarchyItemAsync.GetSupportedPrivilegeSetAsync .

___
<a id="supported_privilege_set"></a>

### `<Static>` SUPPORTED_PRIVILEGE_SET

**● SUPPORTED_PRIVILEGE_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:193*

Refers to @see IAclHierarchyItemAsync.GetSupportedPrivilegeSetAsync

___
<a id="version_history"></a>

### `<Static>` VERSION_HISTORY

**● VERSION_HISTORY**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:188*

Refers to @see IVersionableItemAsync.VersionHistory

___
<a id="nscaldav"></a>

### `<Static>` nsCalDav

**● nsCalDav**: *`string`* =  WebdavConstants.Constants.CalDAV

*Defined in PropertyName.ts:13*

___
<a id="nscalendarserver"></a>

### `<Static>` nsCalendarServer

**● nsCalendarServer**: *`string`* =  Sharing.Constants.CalendarServer

*Defined in PropertyName.ts:14*

___
<a id="nscarddav"></a>

### `<Static>` nsCardDav

**● nsCardDav**: *`string`* =  WebdavConstants.Constants.CardDAV

*Defined in PropertyName.ts:15*

___
<a id="nsdav"></a>

### `<Static>` nsDav

**● nsDav**: *`string`* =  WebdavConstants.Constants.DAV

*Defined in PropertyName.ts:12*

___
<a id="readonlyacl"></a>

### `<Static>` readonlyACL

**● readonlyACL**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:27*

Refers to @see IAclHierarchyItemAsync.GetAclAsync @see IAclHierarchyItemAsync.SetAclAsync .

___
<a id="readonlyacl_restrictions"></a>

### `<Static>` readonlyACL_RESTRICTIONS

**● readonlyACL_RESTRICTIONS**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:32*

Refers to @see IAclHierarchyItemAsync.GetAclRestrictionsAsync .

___
<a id="readonlyalternate_uri_set"></a>

### `<Static>` readonlyALTERNATE_URI_SET

**● readonlyALTERNATE_URI_SET**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:35*

Is not supported.

___
<a id="readonlycomment"></a>

### `<Static>` readonlyCOMMENT

**● readonlyCOMMENT**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:45*

Refers to @see IDeltaVItemAsync.GetCommentAsync .

___
<a id="readonlycreationdate"></a>

### `<Static>` readonlyCREATIONDATE

**● readonlyCREATIONDATE**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:50*

Refers to @see IHierarchyItemAsync.Created .

___
<a id="readonlygetetag"></a>

### `<Static>` readonlyGETETAG

**● readonlyGETETAG**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:40*

Refers to @see IContentAsync.Etag .

___
<a id="readonlyversion_name"></a>

### `<Static>` readonlyVERSION_NAME

**● readonlyVERSION_NAME**: *[PropertyName](propertyname.md)*

*Defined in PropertyName.ts:22*

Refers to @see IVersionAsync.VersionName .

___

## Methods

<a id="gethashcode"></a>

###  GetHashCode

▸ **GetHashCode**(): `number`

*Defined in PropertyName.ts:261*

Returns the hash code for this instance.

**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___
<a id="tostring"></a>

###  ToString

▸ **ToString**(): `string`

*Defined in PropertyName.ts:230*

Returns property name as string.

**Returns:** `string`
String representation.

___
<a id="equals"></a>

###  equals

▸ **equals**(obj: *`Object`*): `boolean`

*Defined in PropertyName.ts:249*

Determines if two property names are equal.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `Object` |  @see PropertyName to compare to. |

**Returns:** `boolean`
@c  true if property names are equal.

___
<a id="operator"></a>

### `<Static>` Operator

▸ **Operator**(name1: *[PropertyName](propertyname.md)*, name2: *[PropertyName](propertyname.md)*): `boolean`

*Defined in PropertyName.ts:240*

Unequality operator.

**Parameters:**

| Param | Type |
| ------ | ------ |
| name1 | [PropertyName](propertyname.md) |
| name2 | [PropertyName](propertyname.md) |

**Returns:** `boolean`
true if property names are not equal.

___

