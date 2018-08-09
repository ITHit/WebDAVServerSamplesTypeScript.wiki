[ithit.webdav.server](../wiki) > [PropertyValue](propertyvalue)

# Class: PropertyValue

Describes one property associated with hierarchy item object.

## Hierarchy

**PropertyValue**

## Index

### Constructors

* [constructor](propertyvalue#constructor)

### Accessors

* [QualifiedName](propertyvalue#qualifiedname)
* [Value](propertyvalue#value)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyValue**(name?: *[PropertyName](propertyname)*, value?: * `undefined` &#124; `string`*): [PropertyValue](propertyvalue)

*Defined in [PropertyValue.ts:18](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyValue.ts#L18)*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` name | [PropertyName](propertyname) |  Property name. |
| `Optional` value |  `undefined` &#124; `string`|  Property value. |

**Returns:** [PropertyValue](propertyvalue)

___

## Accessors

<a id="qualifiedname"></a>

###  QualifiedName

getQualifiedName(): [PropertyName](propertyname)setQualifiedName(value: *[PropertyName](propertyname)*): `void`

*Defined in [PropertyValue.ts:37](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyValue.ts#L37)*

**Returns:** [PropertyName](propertyname)

*Defined in [PropertyValue.ts:40](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyValue.ts#L40)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [PropertyName](propertyname) |

**Returns:** `void`

___
<a id="value"></a>

###  Value

getValue(): `String`setValue(value: *`String`*): `void`

*Defined in [PropertyValue.ts:30](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyValue.ts#L30)*

**Returns:** `String`

*Defined in [PropertyValue.ts:33](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/PropertyValue.ts#L33)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `String` |

**Returns:** `void`

___

