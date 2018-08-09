[ithit.webdav.server](../wiki) > [PropertyName](propertyname)

# Class: PropertyName

Describes property name.

## Hierarchy

**PropertyName**

## Implements

* `IEquatable`<[PropertyName](propertyname)>

## Index

### Constructors

* [constructor](propertyname#constructor)

### Properties

* [Name](propertyname#name)
* [Namespace](propertyname#namespace)
* [ACL](propertyname#acl)
* [ACL_RESTRICTIONS](propertyname#acl_restrictions)
* [ALTERNATE_URI_SET](propertyname#alternate_uri_set)
* [AUTO_VERSION](propertyname#auto_version)
* [COMMENT](propertyname#comment)
* [CREATIONDATE](propertyname#creationdate)
* [CREATOR_DISPLAYNAME](propertyname#creator_displayname)
* [CURRENT_USER_PRINCIPAL](propertyname#current_user_principal)
* [CURRENT_USER_PRIVILEGE_SET](propertyname#current_user_privilege_set)
* [DISPLAYNAME](propertyname#displayname)
* [GETCONTENTLANGUAGE](propertyname#getcontentlanguage)
* [GETCONTENTLENGTH](propertyname#getcontentlength)
* [GETCONTENTTYPE](propertyname#getcontenttype)
* [GETCTAG](propertyname#getctag)
* [GETETAG](propertyname#getetag)
* [GETLASTMODIFIED](propertyname#getlastmodified)
* [GROUP](propertyname#group)
* [GROUP_MEMBERSHIP](propertyname#group_membership)
* [GROUP_MEMBER_SET](propertyname#group_member_set)
* [INHERITED_ACL_SET](propertyname#inherited_acl_set)
* [LOCKDISCOVERY](propertyname#lockdiscovery)
* [OWNER](propertyname#owner)
* [PRINCIPAL_COLLECTION_SET](propertyname#principal_collection_set)
* [PRINCIPAL_URL](propertyname#principal_url)
* [QUOTA_AVAILABLE_BYTES](propertyname#quota_available_bytes)
* [QUOTA_USED_BYTES](propertyname#quota_used_bytes)
* [RESOURCE_TYPE](propertyname#resource_type)
* [SUPPORTED_LOCK](propertyname#supported_lock)
* [SUPPORTED_PRIVILEDGE_SET](propertyname#supported_priviledge_set)
* [SUPPORTED_PRIVILEGE_SET](propertyname#supported_privilege_set)
* [VERSION_HISTORY](propertyname#version_history)
* [VERSION_NAME](propertyname#version_name)
* [nsCalDav](propertyname#nscaldav)
* [nsCalendarServer](propertyname#nscalendarserver)
* [nsCardDav](propertyname#nscarddav)
* [nsDav](propertyname#nsdav)

### Methods

* [GetHashCode](propertyname#gethashcode)
* [ToString](propertyname#tostring)
* [equals](propertyname#equals)
* [Operator](propertyname#operator)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyName**(name?: * `undefined` &#124; `string`*, propNamespace?: * `undefined` &#124; `string`*): [PropertyName](propertyname)

*Defined in [PropertyName.ts:208](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L208)*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` name |  `undefined` &#124; `string`|  Property local name. |
| `Optional` propNamespace |  `undefined` &#124; `string`|  Property namespace. |

**Returns:** [PropertyName](propertyname)

___

## Properties

<a id="name"></a>

###  Name

**● Name**: *`string`*

*Defined in [PropertyName.ts:224](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L224)*

Property local name.

___
<a id="namespace"></a>

###  Namespace

**● Namespace**: *`string`*

*Defined in [PropertyName.ts:221](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L221)*

Property namespace.

___
<a id="acl"></a>

### `<Static>` ACL

**● ACL**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:27](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L27)*

Refers to {@link IAclHierarchyItemAsync#GetAclAsync} {@link IAclHierarchyItemAsync#SetAclAsync} .

___
<a id="acl_restrictions"></a>

### `<Static>` ACL_RESTRICTIONS

**● ACL_RESTRICTIONS**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:32](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L32)*

Refers to {@link IAclHierarchyItemAsync#GetAclRestrictionsAsync} .

___
<a id="alternate_uri_set"></a>

### `<Static>` ALTERNATE_URI_SET

**● ALTERNATE_URI_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:35](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L35)*

Is not supported.

___
<a id="auto_version"></a>

### `<Static>` AUTO_VERSION

**● AUTO_VERSION**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:165](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L165)*

Refers to {@link IVersionableItemAsync#GetAutoVersionAsync}

___
<a id="comment"></a>

### `<Static>` COMMENT

**● COMMENT**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:45](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L45)*

Refers to {@link IDeltaVItemAsync#GetCommentAsync} .

___
<a id="creationdate"></a>

### `<Static>` CREATIONDATE

**● CREATIONDATE**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:50](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L50)*

Refers to {@link IHierarchyItemAsync#Created} .

___
<a id="creator_displayname"></a>

### `<Static>` CREATOR_DISPLAYNAME

**● CREATOR_DISPLAYNAME**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:55](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L55)*

Refers to {@link IDeltaVItemAsync#GetCreatorDisplayNameAsync} .

___
<a id="current_user_principal"></a>

### `<Static>` CURRENT_USER_PRINCIPAL

**● CURRENT_USER_PRINCIPAL**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:198](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L198)*

Refers to {@link IAclHierarchyItemAsync#GetCurrentUserPrincipalAsync} .

___
<a id="current_user_privilege_set"></a>

### `<Static>` CURRENT_USER_PRIVILEGE_SET

**● CURRENT_USER_PRIVILEGE_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:60](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L60)*

Refers to {@link IAclHierarchyItemAsync#GetCurrentUserPrivilegeSetAsync} .

___
<a id="displayname"></a>

### `<Static>` DISPLAYNAME

**● DISPLAYNAME**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:63](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L63)*

Not currently implemented.

___
<a id="getcontentlanguage"></a>

### `<Static>` GETCONTENTLANGUAGE

**● GETCONTENTLANGUAGE**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:66](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L66)*

Not currently implemented.

___
<a id="getcontentlength"></a>

### `<Static>` GETCONTENTLENGTH

**● GETCONTENTLENGTH**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:71](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L71)*

Refers to {@link IContentAsync#ContentLength} .

___
<a id="getcontenttype"></a>

### `<Static>` GETCONTENTTYPE

**● GETCONTENTTYPE**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:76](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L76)*

Refers to {@link IContentAsync#ContentType} .

___
<a id="getctag"></a>

### `<Static>` GETCTAG

**● GETCTAG**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:146](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L146)*

___
<a id="getetag"></a>

### `<Static>` GETETAG

**● GETETAG**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:40](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L40)*

Refers to {@link IContentAsync#Etag} .

___
<a id="getlastmodified"></a>

### `<Static>` GETLASTMODIFIED

**● GETLASTMODIFIED**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:81](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L81)*

Refers to {@link IHierarchyItemAsync#Modified} .

___
<a id="group"></a>

### `<Static>` GROUP

**● GROUP**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:86](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L86)*

Refers to {@link IAclHierarchyItemAsync#GetGroupAsync} .

___
<a id="group_membership"></a>

### `<Static>` GROUP_MEMBERSHIP

**● GROUP_MEMBERSHIP**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:96](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L96)*

Refers to {@link IPrincipalAsync#GetGroupMembershipAsync} .

___
<a id="group_member_set"></a>

### `<Static>` GROUP_MEMBER_SET

**● GROUP_MEMBER_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:91](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L91)*

Refers to {@link IPrincipalAsync#GetGroupMembersAsync} .

___
<a id="inherited_acl_set"></a>

### `<Static>` INHERITED_ACL_SET

**● INHERITED_ACL_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:101](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L101)*

Refers to {@link IAclHierarchyItemAsync#GetInheritedAclSetAsync} .

___
<a id="lockdiscovery"></a>

### `<Static>` LOCKDISCOVERY

**● LOCKDISCOVERY**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:106](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L106)*

Refers to {@link ILockAsync#GetActiveLocksAsync} .

___
<a id="owner"></a>

### `<Static>` OWNER

**● OWNER**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:111](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L111)*

Refers to {@link IAclHierarchyItemAsync#GetOwnerAsync} .

___
<a id="principal_collection_set"></a>

### `<Static>` PRINCIPAL_COLLECTION_SET

**● PRINCIPAL_COLLECTION_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:116](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L116)*

Refers to {@link IAclHierarchyItemAsync#GetPrincipalCollectionSetAsync} .

___
<a id="principal_url"></a>

### `<Static>` PRINCIPAL_URL

**● PRINCIPAL_URL**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:121](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L121)*

Is not directly supported. Is the same as {@link IHierarchyItemAsync#Path} .

___
<a id="quota_available_bytes"></a>

### `<Static>` QUOTA_AVAILABLE_BYTES

**● QUOTA_AVAILABLE_BYTES**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:208](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L208)*

Refers to {@link IQuotaAsync#GetAvailableBytesAsync()} .

___
<a id="quota_used_bytes"></a>

### `<Static>` QUOTA_USED_BYTES

**● QUOTA_USED_BYTES**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:203](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L203)*

Refers to {@link IQuotaAsync#GetUsedBytesAsync()} .

___
<a id="resource_type"></a>

### `<Static>` RESOURCE_TYPE

**● RESOURCE_TYPE**: *[PropertyName](propertyname)* =  new PropertyName(WebdavConstants.PropertyNames.RESOURCETYPE, PropertyName.nsDav)

*Defined in [PropertyName.ts:16](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L16)*

___
<a id="supported_lock"></a>

### `<Static>` SUPPORTED_LOCK

**● SUPPORTED_LOCK**: *[PropertyName](propertyname)* =  new PropertyName(WebdavConstants.PropertyNames.SUPPORTEDLOCK, PropertyName.nsDav)

*Defined in [PropertyName.ts:17](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L17)*

___
<a id="supported_priviledge_set"></a>

### `<Static>` SUPPORTED_PRIVILEDGE_SET

**● SUPPORTED_PRIVILEDGE_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:126](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L126)*

Refers to {@link IAclHierarchyItemAsync#GetSupportedPrivilegeSetAsync} .

___
<a id="supported_privilege_set"></a>

### `<Static>` SUPPORTED_PRIVILEGE_SET

**● SUPPORTED_PRIVILEGE_SET**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:193](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L193)*

Refers to {@link IAclHierarchyItemAsync#GetSupportedPrivilegeSetAsync}

___
<a id="version_history"></a>

### `<Static>` VERSION_HISTORY

**● VERSION_HISTORY**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:188](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L188)*

Refers to {@link IVersionableItemAsync#VersionHistory}

___
<a id="version_name"></a>

### `<Static>` VERSION_NAME

**● VERSION_NAME**: *[PropertyName](propertyname)*

*Defined in [PropertyName.ts:22](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L22)*

Refers to {@link IVersionAsync#VersionName} .

___
<a id="nscaldav"></a>

### `<Static>` nsCalDav

**● nsCalDav**: *`string`* =  WebdavConstants.Constants.CalDAV

*Defined in [PropertyName.ts:13](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L13)*

___
<a id="nscalendarserver"></a>

### `<Static>` nsCalendarServer

**● nsCalendarServer**: *`string`* =  Sharing.Constants.CalendarServer

*Defined in [PropertyName.ts:14](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L14)*

___
<a id="nscarddav"></a>

### `<Static>` nsCardDav

**● nsCardDav**: *`string`* =  WebdavConstants.Constants.CardDAV

*Defined in [PropertyName.ts:15](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L15)*

___
<a id="nsdav"></a>

### `<Static>` nsDav

**● nsDav**: *`string`* =  WebdavConstants.Constants.DAV

*Defined in [PropertyName.ts:12](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L12)*

___

## Methods

<a id="gethashcode"></a>

###  GetHashCode

▸ **GetHashCode**(): `number`

*Defined in [PropertyName.ts:261](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L261)*

Returns the hash code for this instance.

**Returns:** `number`
A 32-bit signed integer that is the hash code for this instance.

___
<a id="tostring"></a>

###  ToString

▸ **ToString**(): `string`

*Defined in [PropertyName.ts:230](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L230)*

Returns property name as string.

**Returns:** `string`
String representation.

___
<a id="equals"></a>

###  equals

▸ **equals**(obj: *`Object`*): `boolean`

*Defined in [PropertyName.ts:249](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L249)*

Determines if two property names are equal.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `Object` |  to compare to. |

**Returns:** `boolean`
@c  true if property names are equal.

___
<a id="operator"></a>

### `<Static>` Operator

▸ **Operator**(name1: *[PropertyName](propertyname)*, name2: *[PropertyName](propertyname)*): `boolean`

*Defined in [PropertyName.ts:240](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyName.ts#L240)*

Unequality operator.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name1 | [PropertyName](propertyname) |  First name. |
| name2 | [PropertyName](propertyname) |  Second name. |

**Returns:** `boolean`
true if property names are not equal.

___

