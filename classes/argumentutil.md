[ithit.webdav.server](../wiki) > [ArgumentUtil](argumentutil)

# Class: ArgumentUtil

Utility to check arguments.

## Hierarchy

**ArgumentUtil**

## Index

### Methods

* [CheckArgument](argumentutil#checkargument)
* [CheckArgumentNotNull](argumentutil#checkargumentnotnull)

---

## Methods

<a id="checkargument"></a>

### `<Static>` CheckArgument

▸ **CheckArgument**(b: *`boolean`*, s: *`string`*): `void`

*Defined in [Impl/ArgumentUtil.ts:26](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Impl/ArgumentUtil.ts#L26)*

Checks argument for certain condition.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| b | `boolean` |  Condition result. |
| s | `string` |  Argument name. |

**Returns:** `void`

___
<a id="checkargumentnotnull"></a>

### `<Static>` CheckArgumentNotNull

▸ **CheckArgumentNotNull**(obj: *`Object`*, paramName: *`string`*): `void`

*Defined in [Impl/ArgumentUtil.ts:15](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/Impl/ArgumentUtil.ts#L15)*

Checks that argument is not null.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `Object` |  Argument to check. |
| paramName | `string` |  Argument name. |

**Returns:** `void`

___

