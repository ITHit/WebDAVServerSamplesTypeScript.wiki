[ithit.webdav.server](../wiki) > [L:](l_) > [PropertyName](l_.propertyname)

# Class: PropertyName

Describes property name.

## Hierarchy

**PropertyName**

## Implements

* `IEquatable`<[PropertyName](l_.propertyname)>

## Index

### Constructors

* [constructor](l_.propertyname#constructor)

### Properties

* [Name](l_.propertyname#name)
* [Namespace](l_.propertyname#namespace)
* [ACL](l_.propertyname#acl)
* [ACL_RESTRICTIONS](l_.propertyname#acl_restrictions)
* [ALTERNATE_URI_SET](l_.propertyname#alternate_uri_set)
* [AUTO_VERSION](l_.propertyname#auto_version)
* [COMMENT](l_.propertyname#comment)
* [CREATIONDATE](l_.propertyname#creationdate)
* [CREATOR_DISPLAYNAME](l_.propertyname#creator_displayname)
* [CURRENT_USER_PRINCIPAL](l_.propertyname#current_user_principal)
* [CURRENT_USER_PRIVILEGE_SET](l_.propertyname#current_user_privilege_set)
* [DISPLAYNAME](l_.propertyname#displayname)
* [GETCONTENTLANGUAGE](l_.propertyname#getcontentlanguage)
* [GETCONTENTLENGTH](l_.propertyname#getcontentlength)
* [GETCONTENTTYPE](l_.propertyname#getcontenttype)
* [GETCTAG](l_.propertyname#getctag)
* [GETETAG](l_.propertyname#getetag)
* [GETLASTMODIFIED](l_.propertyname#getlastmodified)
* [GROUP](l_.propertyname#group)
* [GROUP_MEMBERSHIP](l_.propertyname#group_membership)
* [GROUP_MEMBER_SET](l_.propertyname#group_member_set)
* [INHERITED_ACL_SET](l_.propertyname#inherited_acl_set)
* [LOCKDISCOVERY](l_.propertyname#lockdiscovery)
* [OWNER](l_.propertyname#owner)
* [PRINCIPAL_COLLECTION_SET](l_.propertyname#principal_collection_set)
* [PRINCIPAL_URL](l_.propertyname#principal_url)
* [QUOTA_AVAILABLE_BYTES](l_.propertyname#quota_available_bytes)
* [QUOTA_USED_BYTES](l_.propertyname#quota_used_bytes)
* [RESOURCE_TYPE](l_.propertyname#resource_type)
* [SUPPORTED_LOCK](l_.propertyname#supported_lock)
* [SUPPORTED_PRIVILEDGE_SET](l_.propertyname#supported_priviledge_set)
* [SUPPORTED_PRIVILEGE_SET](l_.propertyname#supported_privilege_set)
* [VERSION_HISTORY](l_.propertyname#version_history)
* [VERSION_NAME](l_.propertyname#version_name)
* [nsCalDav](l_.propertyname#nscaldav)
* [nsCalendarServer](l_.propertyname#nscalendarserver)
* [nsCardDav](l_.propertyname#nscarddav)
* [nsDav](l_.propertyname#nsdav)

### Methods

* [GetHashCode](l_.propertyname#gethashcode)
* [ToString](l_.propertyname#tostring)
* [equals](l_.propertyname#equals)
* [Operator](l_.propertyname#operator)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyName**(name?: * `undefined` &#124; `string`*, propNamespace?: * `string` &#124; `null`*): [PropertyName](l_.propertyname)

*Defined in PropertyName.ts:208*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` name |  `undefined` &#124; `string`|  Property local name. |
| `Optional` propNamespace |  `string` &#124; `null`|  Property namespace. |

**Returns:** [PropertyName](l_.propertyname)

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
<a id="acl"></a>

### `<Static>` ACL

**● ACL**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:27*

Refers to {@link IAclHierarchyItemAsync.GetAclAsync} {@link IAclHierarchyItemAsync.SetAclAsync} .

___
<a id="acl_restrictions"></a>

### `<Static>` ACL_RESTRICTIONS

**● ACL_RESTRICTIONS**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:32*

Refers to {@link IAclHierarchyItemAsync.GetAclRestrictionsAsync} .

___
<a id="alternate_uri_set"></a>

### `<Static>` ALTERNATE_URI_SET

**● ALTERNATE_URI_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:35*

Is not supported.

___
<a id="auto_version"></a>

### `<Static>` AUTO_VERSION

**● AUTO_VERSION**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:165*

Refers to {@link IVersionableItemAsync.GetAutoVersionAsync}

___
<a id="comment"></a>

### `<Static>` COMMENT

**● COMMENT**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:45*

Refers to {@link IDeltaVItemAsync.GetCommentAsync} .

___
<a id="creationdate"></a>

### `<Static>` CREATIONDATE

**● CREATIONDATE**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:50*

Refers to [IHierarchyItem.Created](l_.ihierarchyitem#created) .

___
<a id="creator_displayname"></a>

### `<Static>` CREATOR_DISPLAYNAME

**● CREATOR_DISPLAYNAME**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:55*

Refers to {@link IDeltaVItemAsync.GetCreatorDisplayNameAsync} .

___
<a id="current_user_principal"></a>

### `<Static>` CURRENT_USER_PRINCIPAL

**● CURRENT_USER_PRINCIPAL**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:198*

Refers to {@link IAclHierarchyItemAsync.GetCurrentUserPrincipalAsync} .

___
<a id="current_user_privilege_set"></a>

### `<Static>` CURRENT_USER_PRIVILEGE_SET

**● CURRENT_USER_PRIVILEGE_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:60*

Refers to {@link IAclHierarchyItemAsync.GetCurrentUserPrivilegeSetAsync} .

___
<a id="displayname"></a>

### `<Static>` DISPLAYNAME

**● DISPLAYNAME**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:63*

Not currently implemented.

___
<a id="getcontentlanguage"></a>

### `<Static>` GETCONTENTLANGUAGE

**● GETCONTENTLANGUAGE**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:66*

Not currently implemented.

___
<a id="getcontentlength"></a>

### `<Static>` GETCONTENTLENGTH

**● GETCONTENTLENGTH**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:71*

Refers to [IContent.ContentLength](l_.icontent#contentlength) .

___
<a id="getcontenttype"></a>

### `<Static>` GETCONTENTTYPE

**● GETCONTENTTYPE**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:76*

Refers to [IContent.ContentType](l_.icontent#contenttype) .

___
<a id="getctag"></a>

### `<Static>` GETCTAG

**● GETCTAG**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:146*

___
<a id="getetag"></a>

### `<Static>` GETETAG

**● GETETAG**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:40*

Refers to [IContent.Etag](l_.icontent#etag) .

___
<a id="getlastmodified"></a>

### `<Static>` GETLASTMODIFIED

**● GETLASTMODIFIED**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:81*

Refers to [IHierarchyItem.Modified](l_.ihierarchyitem#modified) .

___
<a id="group"></a>

### `<Static>` GROUP

**● GROUP**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:86*

Refers to {@link IAclHierarchyItemAsync.GetGroupAsync} .

___
<a id="group_membership"></a>

### `<Static>` GROUP_MEMBERSHIP

**● GROUP_MEMBERSHIP**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:96*

Refers to {@link IPrincipalAsync.GetGroupMembershipAsync} .

___
<a id="group_member_set"></a>

### `<Static>` GROUP_MEMBER_SET

**● GROUP_MEMBER_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:91*

Refers to {@link IPrincipalAsync.GetGroupMembersAsync} .

___
<a id="inherited_acl_set"></a>

### `<Static>` INHERITED_ACL_SET

**● INHERITED_ACL_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:101*

Refers to {@link IAclHierarchyItemAsync.GetInheritedAclSetAsync} .

___
<a id="lockdiscovery"></a>

### `<Static>` LOCKDISCOVERY

**● LOCKDISCOVERY**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:106*

Refers to {@link ILockAsync.GetActiveLocksAsync} .

___
<a id="owner"></a>

### `<Static>` OWNER

**● OWNER**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:111*

Refers to {@link IAclHierarchyItemAsync.GetOwnerAsync} .

___
<a id="principal_collection_set"></a>

### `<Static>` PRINCIPAL_COLLECTION_SET

**● PRINCIPAL_COLLECTION_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:116*

Refers to {@link IAclHierarchyItemAsync.GetPrincipalCollectionSetAsync} .

___
<a id="principal_url"></a>

### `<Static>` PRINCIPAL_URL

**● PRINCIPAL_URL**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:121*

Is not directly supported. Is the same as [IHierarchyItem.Path](l_.ihierarchyitem#path) .

___
<a id="quota_available_bytes"></a>

### `<Static>` QUOTA_AVAILABLE_BYTES

**● QUOTA_AVAILABLE_BYTES**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:208*

Refers to {@link IQuotaAsync.GetAvailableBytesAsync()} .

___
<a id="quota_used_bytes"></a>

### `<Static>` QUOTA_USED_BYTES

**● QUOTA_USED_BYTES**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:203*

Refers to {@link IQuotaAsync.GetUsedBytesAsync()} .

___
<a id="resource_type"></a>

### `<Static>` RESOURCE_TYPE

**● RESOURCE_TYPE**: *[PropertyName](l_.propertyname)* =  new PropertyName(WebdavConstants.PropertyNames.RESOURCETYPE, PropertyName.nsDav)

*Defined in PropertyName.ts:16*

___
<a id="supported_lock"></a>

### `<Static>` SUPPORTED_LOCK

**● SUPPORTED_LOCK**: *[PropertyName](l_.propertyname)* =  new PropertyName(WebdavConstants.PropertyNames.SUPPORTEDLOCK, PropertyName.nsDav)

*Defined in PropertyName.ts:17*

___
<a id="supported_priviledge_set"></a>

### `<Static>` SUPPORTED_PRIVILEDGE_SET

**● SUPPORTED_PRIVILEDGE_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:126*

Refers to {@link IAclHierarchyItemAsync.GetSupportedPrivilegeSetAsync} .

___
<a id="supported_privilege_set"></a>

### `<Static>` SUPPORTED_PRIVILEGE_SET

**● SUPPORTED_PRIVILEGE_SET**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:193*

Refers to {@link IAclHierarchyItemAsync.GetSupportedPrivilegeSetAsync}

___
<a id="version_history"></a>

### `<Static>` VERSION_HISTORY

**● VERSION_HISTORY**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:188*

Refers to {@link IVersionableItemAsync.VersionHistory}

___
<a id="version_name"></a>

### `<Static>` VERSION_NAME

**● VERSION_NAME**: *[PropertyName](l_.propertyname)*

*Defined in PropertyName.ts:22*

Refers to [IVersion.VersionName](l_.iversion#versionname) .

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
| obj | `Object` |  to compare to. |

**Returns:** `boolean`
@c  true if property names are equal.

___
<a id="operator"></a>

### `<Static>` Operator

▸ **Operator**(name1: *[PropertyName](l_.propertyname)*, name2: *[PropertyName](l_.propertyname)*): `boolean`

*Defined in PropertyName.ts:240*

Unequality operator.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| name1 | [PropertyName](l_.propertyname) |  First name. |
| name2 | [PropertyName](l_.propertyname) |  Second name. |

**Returns:** `boolean`
true if property names are not equal.

___

