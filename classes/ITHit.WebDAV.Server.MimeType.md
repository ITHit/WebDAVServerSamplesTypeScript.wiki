[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [MimeType](ITHit.WebDAV.Server.MimeType)

# Class: MimeType

Provides functionality for getting mime type by file extension.

#####
*__description__*:   

The [getMimeType](ITHit.WebDAV.Server.MimeType#getmimetype) static method of this class returns mime type by provided file extension. The class is usually utilized in implementation. The mime-type is returned in a Content-Type header with GET request. The set of values can be extended with using [extendTypesTable](ITHit.WebDAV.Server.MimeType#extendtypestable) method.

When deciding which action to perform when downloading a file some WebDAV clients and browsers (such as Internet Explorer) rely on file extension, while others (such as Firefox) rely on Content-Type header returned by server. For identical behavior in all browsers and WebDAV clients your server must return a correct mime-type with a requested file.

## Hierarchy

**MimeType**

## Index

### Methods

* [extendTypesTable](ITHit.WebDAV.Server.MimeType#extendtypestable)
* [getMimeType](ITHit.WebDAV.Server.MimeType#getmimetype)

---

## Methods

<a id="extendtypestable"></a>

### `<Static>` extendTypesTable

▸ **extendTypesTable**(extension: *`string`*, mimeType: *`string`*): `void`

*Defined in MimeType.d.ts:17*

Extends the list of content types or replaces existing value with a new one.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| extension | `string` |  File extension. |
| mimeType | `string` |  File mime type. |

**Returns:** `void`

___
<a id="getmimetype"></a>

### `<Static>` getMimeType

▸ **getMimeType**(extension: *`string`*): `string`

*Defined in MimeType.d.ts:25*

Returns the mime type corresponding to file extension.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| extension | `string` |  File extension. |

**Returns:** `string`
String representing mime-type or null if mime-type was not found for the specified extension.

___

