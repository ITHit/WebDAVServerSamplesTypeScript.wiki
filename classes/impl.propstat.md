[ithit.webdav.server](../wiki) > [Impl](impl) > [PropStat](impl.propstat)

# Class: PropStat

Status for a number of properties to be included into multistatus response.

## Hierarchy

**PropStat**

## Index

### Constructors

* [constructor](impl.propstat#constructor)

### Accessors

* [Exception](impl.propstat#exception)
* [Properties](impl.propstat#properties)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new PropStat**(property: *`IEnumerable`<[PropertyValue](propertyvalue)>*, exception?: *[DavException](davexception)*): [PropStat](impl.propstat)

*Defined in Impl.module/Multistatus/PropStat.ts:15*

Initializes new instance.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| property | `IEnumerable`<[PropertyValue](propertyvalue)> |  list of properties with the same status. |
| `Optional` exception | [DavException](davexception) |

**Returns:** [PropStat](impl.propstat)

___

## Accessors

<a id="exception"></a>

###  Exception

getException():  [DavException](davexception) &#124; `undefined`

*Defined in Impl.module/Multistatus/PropStat.ts:45*

**Returns:**  [DavException](davexception) &#124; `undefined`

___
<a id="properties"></a>

###  Properties

getProperties(): `IList`<[PropertyValue](propertyvalue)>

*Defined in Impl.module/Multistatus/PropStat.ts:41*

Retrieves list of properties with the same status.

**Returns:** `IList`<[PropertyValue](propertyvalue)>
list of properties.

___

