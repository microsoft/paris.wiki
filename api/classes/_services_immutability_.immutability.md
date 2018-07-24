[wcdportal.paris](../README.md) > ["services/immutability"](../modules/_services_immutability_.md) > [Immutability](../classes/_services_immutability_.immutability.md)

# Class: Immutability

## Hierarchy

**Immutability**

## Index

### Methods

* [freeze](_services_immutability_.immutability.md#freeze)
* [unfreeze](_services_immutability_.immutability.md#unfreeze)

---

## Methods

<a id="freeze"></a>

### `<Static>` freeze

▸ **freeze**T(obj: *`T`*, excluded?: *`Set`<`any`>*): `Readonly`<`T`>

*Defined in [services/immutability.ts:10](https://github.com/Microsoft/paris/blob/07738f6/lib/services/immutability.ts#L10)*

Deep-freezes an object

**Type parameters:**

#### T 
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| obj | `T` |  The object to freeze |
| `Optional` excluded | `Set`<`any`> |  For internal use, used to avoid infinite recursion, when a parent object is references in one of its children |

**Returns:** `Readonly`<`T`>

___
<a id="unfreeze"></a>

### `<Static>` unfreeze

▸ **unfreeze**T(obj: *`Readonly`<`T`>*): `T`

*Defined in [services/immutability.ts:25](https://github.com/Microsoft/paris/blob/07738f6/lib/services/immutability.ts#L25)*

**Type parameters:**

#### T 
**Parameters:**

| Param | Type |
| ------ | ------ |
| obj | `Readonly`<`T`> |

**Returns:** `T`

___

