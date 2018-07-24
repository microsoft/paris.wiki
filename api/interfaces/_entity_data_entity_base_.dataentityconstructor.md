[wcdportal.paris](../README.md) > ["entity/data-entity.base"](../modules/_entity_data_entity_base_.md) > [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)

# Interface: DataEntityConstructor

## Type parameters
#### TEntity :  [ModelBase](../classes/_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

 [DataEntityType](_entity_data_entity_base_.dataentitytype.md)<`TEntity`, `TRawData`>

**↳ DataEntityConstructor**

## Index

### Constructors

* [constructor](_entity_data_entity_base_.dataentityconstructor.md#constructor)

### Properties

* [entityConfig](_entity_data_entity_base_.dataentityconstructor.md#entityconfig)
* [pluralName](_entity_data_entity_base_.dataentityconstructor.md#pluralname)
* [singularName](_entity_data_entity_base_.dataentityconstructor.md#singularname)
* [valueObjectConfig](_entity_data_entity_base_.dataentityconstructor.md#valueobjectconfig)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new DataEntityConstructor**(data?: *`any`*, rawData?: *`TRawData`*): `TEntity`

*Overrides [DataEntityType](_entity_data_entity_base_.dataentitytype.md).[constructor](_entity_data_entity_base_.dataentitytype.md#constructor)*

*Defined in [entity/data-entity.base.ts:6](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/data-entity.base.ts#L6)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` data | `any` |
| `Optional` rawData | `TRawData` |

**Returns:** `TEntity`

___

## Properties

<a id="entityconfig"></a>

### `<Optional>` entityConfig

**● entityConfig**: *[ModelEntity](../classes/_entity_entity_config_.modelentity.md)<`TEntity`, `TRawData`>*

*Inherited from [DataEntityType](_entity_data_entity_base_.dataentitytype.md).[entityConfig](_entity_data_entity_base_.dataentitytype.md#entityconfig)*

*Defined in [entity/data-entity.base.ts:14](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/data-entity.base.ts#L14)*

___
<a id="pluralname"></a>

### `<Optional>` pluralName

**● pluralName**: *`string`*

*Inherited from [DataEntityType](_entity_data_entity_base_.dataentitytype.md).[pluralName](_entity_data_entity_base_.dataentitytype.md#pluralname)*

*Defined in [entity/data-entity.base.ts:13](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/data-entity.base.ts#L13)*

___
<a id="singularname"></a>

### `<Optional>` singularName

**● singularName**: *`string`*

*Inherited from [DataEntityType](_entity_data_entity_base_.dataentitytype.md).[singularName](_entity_data_entity_base_.dataentitytype.md#singularname)*

*Defined in [entity/data-entity.base.ts:12](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/data-entity.base.ts#L12)*

___
<a id="valueobjectconfig"></a>

### `<Optional>` valueObjectConfig

**● valueObjectConfig**: *[EntityConfigBase](../classes/_entity_entity_config_base_.entityconfigbase.md)*

*Inherited from [DataEntityType](_entity_data_entity_base_.dataentitytype.md).[valueObjectConfig](_entity_data_entity_base_.dataentitytype.md#valueobjectconfig)*

*Defined in [entity/data-entity.base.ts:15](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/data-entity.base.ts#L15)*

___

