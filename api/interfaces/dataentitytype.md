[wcdportal.paris](../README.md) > [DataEntityType](../interfaces/dataentitytype.md)

# Interface: DataEntityType

## Type parameters
#### TEntity :  [ModelBase](../classes/modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

**DataEntityType**

↳  [DataEntityConstructor](dataentityconstructor.md)

## Index

### Constructors

* [constructor](dataentitytype.md#constructor)

### Properties

* [entityConfig](dataentitytype.md#entityconfig)
* [pluralName](dataentitytype.md#pluralname)
* [singularName](dataentitytype.md#singularname)
* [valueObjectConfig](dataentitytype.md#valueobjectconfig)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataEntityType**(data?: *[EntityModelConfigBase](entitymodelconfigbase.md)*, rawData?: *`any`*): `TEntity`

*Defined in [entity/data-entity.base.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L10)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` data | [EntityModelConfigBase](entitymodelconfigbase.md) |
| `Optional` rawData | `any` |

**Returns:** `TEntity`

___

## Properties

<a id="entityconfig"></a>

### `<Optional>` entityConfig

**● entityConfig**: *[ModelEntity](../classes/modelentity.md)<`TEntity`, `TRawData`>*

*Defined in [entity/data-entity.base.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L14)*

___
<a id="pluralname"></a>

### `<Optional>` pluralName

**● pluralName**: *`string`*

*Defined in [entity/data-entity.base.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L13)*

___
<a id="singularname"></a>

### `<Optional>` singularName

**● singularName**: *`string`*

*Defined in [entity/data-entity.base.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L12)*

___
<a id="valueobjectconfig"></a>

### `<Optional>` valueObjectConfig

**● valueObjectConfig**: *[EntityConfigBase](../classes/entityconfigbase.md)*

*Defined in [entity/data-entity.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/data-entity.base.ts#L15)*

___

