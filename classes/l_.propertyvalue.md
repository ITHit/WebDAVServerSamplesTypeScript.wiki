[ithit.webdav.server](../wiki) > [L:](l_) > [PropertyValue](l_.propertyvalue)

# Class: PropertyValue

Describes one property associated with hierarchy item object.

## Hierarchy

**PropertyValue**

## Index

### Constructors

* [constructor](l_.propertyvalue#constructor)

### Accessors

* [QualifiedName](l_.propertyvalue#qualifiedname)
* [Value](l_.propertyvalue#value)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropertyValue**(name?: *[PropertyName](l_.propertyname)*, value?: * `undefined` &#124; `string`*): [PropertyValue](l_.propertyvalue)

*Defined in PropertyValue.ts:18*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` name | [PropertyName](l_.propertyname) |  Property name. |
| `Optional` value |  `undefined` &#124; `string`|  Property value. |

**Returns:** [PropertyValue](l_.propertyvalue)

___

## Accessors

<a id="qualifiedname"></a>

###  QualifiedName

getQualifiedName(): [PropertyName](l_.propertyname)setQualifiedName(value: *[PropertyName](l_.propertyname)*): `void`

*Defined in PropertyValue.ts:37*

**Returns:** [PropertyName](l_.propertyname)

*Defined in PropertyValue.ts:40*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | [PropertyName](l_.propertyname) |

**Returns:** `void`

___
<a id="value"></a>

###  Value

getValue(): `String`setValue(value: *`String`*): `void`

*Defined in PropertyValue.ts:30*

**Returns:** `String`

*Defined in PropertyValue.ts:33*

**Parameters:**

| Param | Type |
| ------ | ------ |
| value | `String` |

**Returns:** `void`

___

