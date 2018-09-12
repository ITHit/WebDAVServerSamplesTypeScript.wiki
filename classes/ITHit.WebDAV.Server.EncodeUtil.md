[](Home) > [ITHit](ITHit) > [WebDAV](ITHit.WebDAV) > [Server](ITHit.WebDAV.Server) > [EncodeUtil](ITHit.WebDAV.Server.EncodeUtil)

# Class: EncodeUtil

Encodes/Decodes url parts.

#####
*__description__*:   
This class shall be used to encode/decode parts of urls. Unlike class provided with .Net, this class encodes ' '(space) as %2b.

## Hierarchy

**EncodeUtil**

## Index

### Methods

* [decodeUrlPart](ITHit.WebDAV.Server.EncodeUtil#decodeurlpart)
* [encodeUrlPart](ITHit.WebDAV.Server.EncodeUtil#encodeurlpart)

---

## Methods

<a id="decodeurlpart"></a>

### `<Static>` decodeUrlPart

▸ **decodeUrlPart**(part: *`string`*): `string`

*Defined in EncodeUtil.d.ts:25*

Decodes url part.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| part | `string` |  Url part to decode. |

**Returns:** `string`
Decoded url part.

___
<a id="encodeurlpart"></a>

### `<Static>` encodeUrlPart

▸ **encodeUrlPart**(part: *`string`*): `string`

*Defined in EncodeUtil.d.ts:17*

Encodes url part.

#####

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| part | `string` |  Url part to encode. |

**Returns:** `string`
Encoded url part.

___

