[ithit.webdav.server](../wiki) > [L:](l_) > [EncodeUtil](l_.encodeutil)

# Class: EncodeUtil

Encodes/Decodes url parts.
*__remarks__*: This class shall be used to encode/decode parts of urls. Unlike {@link HttpUtility} class provided with .Net, this class encodes ' '(space) as %2b.

## Hierarchy

**EncodeUtil**

## Index

### Methods

* [DecodeUrlPart](l_.encodeutil#decodeurlpart)
* [EncodeUrlPart](l_.encodeutil#encodeurlpart)

---

## Methods

<a id="decodeurlpart"></a>

### `<Static>` DecodeUrlPart

▸ **DecodeUrlPart**(part: *`string`*): `string`

*Defined in EncodeUtil.ts:26*

Decodes url part.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| part | `string` |  Url part to decode. |

**Returns:** `string`
Decoded url part.

___
<a id="encodeurlpart"></a>

### `<Static>` EncodeUrlPart

▸ **EncodeUrlPart**(part: *`string`*): `string`

*Defined in EncodeUtil.ts:13*

Encodes url part.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| part | `string` |  Url part to encode. |

**Returns:** `string`
Encoded url part.

___

