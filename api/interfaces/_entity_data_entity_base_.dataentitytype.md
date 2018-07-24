[wcdportal.paris](../README.md) > ["entity/data-entity.base"](../modules/_entity_data_entity_base_.md) > [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)

# Interface: DataEntityType

## Type parameters
#### TEntity :  [ModelBase](../classes/_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

**DataEntityType**

↳  [DataEntityConstructor](_entity_data_entity_base_.dataentityconstructor.md)

## Index

### Constructors

* [constructor](_entity_data_entity_base_.dataentitytype.md#constructor)

### Properties

* [entityConfig](_entity_data_entity_base_.dataentitytype.md#entityconfig)
* [pluralName](_entity_data_entity_base_.dataentitytype.md#pluralname)
* [singularName](_entity_data_entity_base_.dataentitytype.md#singularname)
* [valueObjectConfig](_entity_data_entity_base_.dataentitytype.md#valueobjectconfig)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataEntityType**(data?: *[EntityModelConfigBase](_models_entity_config_base_interface_.entitymodelconfigbase.md)*, rawData?: *`any`*): `TEntity`

*Defined in [entity/data-entity.base.ts:10](https://github.com/Microsoft/paris/blob/953918e/lib/entity/data-entity.base.ts#L10)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` data | [EntityModelConfigBase](_models_entity_config_base_interface_.entitymodelconfigbase.md) |
| `Optional` rawData | `any` |

**Returns:** `TEntity`

___

## Properties

<a id="entityconfig"></a>

### `<Optional>` entityConfig

**● entityConfig**: *[ModelEntity](../classes/_entity_entity_config_.modelentity.md)<`TEntity`, `TRawData`>*

*Defined in [entity/data-entity.base.ts:14](https://github.com/Microsoft/paris/blob/953918e/lib/entity/data-entity.base.ts#L14)*

___
<a id="pluralname"></a>

### `<Optional>` pluralName

**● pluralName**: *`string`*

*Defined in [entity/data-entity.base.ts:13](https://github.com/Microsoft/paris/blob/953918e/lib/entity/data-entity.base.ts#L13)*

___
<a id="singularname"></a>

### `<Optional>` singularName

**● singularName**: *`string`*

*Defined in [entity/data-entity.base.ts:12](https://github.com/Microsoft/paris/blob/953918e/lib/entity/data-entity.base.ts#L12)*

___
<a id="valueobjectconfig"></a>

### `<Optional>` valueObjectConfig

**● valueObjectConfig**: *[EntityConfigBase](../classes/_entity_entity_config_base_.entityconfigbase.md)*

*Defined in [entity/data-entity.base.ts:15](https://github.com/Microsoft/paris/blob/953918e/lib/entity/data-entity.base.ts#L15)*

___

