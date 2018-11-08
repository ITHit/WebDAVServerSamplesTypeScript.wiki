[ithit.webdav.server](Home) > [EncodeUtil](ITHit.WebDAV.Server.EncodeUtil)

# Class: EncodeUtil


Encodes/Decodes url parts.



 *__remarks__*: 

This class shall be used to encode/decode parts of urls. Unlike {@link HttpUtility} class provided with .Net, this class encodes ' '(space) as %2b.
 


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

*Defined in EncodeUtil.ts:27*


Decodes url part.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| part | `string` |  Url part to decode. |

**Returns:** `string`
Decoded url part.

___
<a id="encodeurlpart"></a>

### `<Static>` encodeUrlPart

▸ **encodeUrlPart**(part: *`string`*): `string`

*Defined in EncodeUtil.ts:14*


Encodes url part.


**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| part | `string` |  Url part to encode. |

**Returns:** `string`
Encoded url part.

___

