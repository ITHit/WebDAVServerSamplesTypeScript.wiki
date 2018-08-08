[ithit.webdav.server](../README.md) > [PropertyValue](../classes/propertyvalue.md)

# Class: PropertyValue

Describes one property associated with hierarchy item object.

## Hierarchy

**PropertyValue**

## Index

### Constructors

* [constructor](propertyvalue.md#constructor)

### Accessors

* [QualifiedName](propertyvalue.md#qualifiedname)
* [Value](propertyvalue.md#value)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyValue**(name?: *[PropertyName](propertyname.md)*, value?: * `undefined` &#124; `string`*): [PropertyValue](propertyvalue.md)

*Defined in [PropertyValue.ts:18](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/PropertyValue.ts#L18)*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` name | [PropertyName](propertyname.md) |  Property name. |
| `Optional` value |  `undefined` &#124; `string`|  Property value. |

**Returns:** [PropertyValue](propertyvalue.md)

___

## Accessors

<a id="qualifiedname"></a>

###  QualifiedName

getQualifiedName(): [PropertyName](propertyname.md)setQualifiedName(value: *[PropertyName](propertyname.md)*): `void`

*Defined in [PropertyValue.ts:37](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/PropertyValue.ts#L37)*

**Returns:** [PropertyName](propertyname.md)

*Defined in [PropertyValue.ts:40](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/PropertyValue.ts#L40)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [PropertyName](propertyname.md) |

**Returns:** `void`

___
<a id="value"></a>

###  Value

getValue(): `String`setValue(value: *`String`*): `void`

*Defined in [PropertyValue.ts:30](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/PropertyValue.ts#L30)*

**Returns:** `String`

*Defined in [PropertyValue.ts:33](https://github.com/ITHit/WebDAVServerTypeScript/blob/9abfe0e/PropertyValue.ts#L33)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `String` |

**Returns:** `void`

___

