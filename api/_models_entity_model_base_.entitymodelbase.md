[wcdportal.paris](../README.md) > ["models/entity-model.base"](../modules/_models_entity_model_base_.md) > [EntityModelBase](../classes/_models_entity_model_base_.entitymodelbase.md)

# Class: EntityModelBase

## Type parameters
#### TId :  [EntityId](../modules/_models_entity_id_type_.md#entityid)
#### TRawData 
## Hierarchy

 [ModelBase](_models_model_base_.modelbase.md)<`TRawData`>

**↳ EntityModelBase**

↳  [Todo](_mock_todo_entity_.todo.md)

## Index

### Constructors

* [constructor](_models_entity_model_base_.entitymodelbase.md#constructor)

### Properties

* [$parent](_models_entity_model_base_.entitymodelbase.md#_parent)
* [id](_models_entity_model_base_.entitymodelbase.md#id)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new EntityModelBase**(data: *[EntityModelConfigBase](../interfaces/_models_entity_config_base_interface_.entitymodelconfigbase.md)*): [EntityModelBase](_models_entity_model_base_.entitymodelbase.md)

*Overrides [ModelBase](_models_model_base_.modelbase.md).[constructor](_models_model_base_.modelbase.md#constructor)*

*Defined in [models/entity-model.base.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/models/entity-model.base.ts#L8)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | [EntityModelConfigBase](../interfaces/_models_entity_config_base_interface_.entitymodelconfigbase.md) |

**Returns:** [EntityModelBase](_models_entity_model_base_.entitymodelbase.md)

___

## Properties

<a id="_parent"></a>

### `<Optional>` $parent

**● $parent**: *[ModelBase](_models_model_base_.modelbase.md)*

*Inherited from [ModelBase](_models_model_base_.modelbase.md).[$parent](_models_model_base_.modelbase.md#_parent)*

*Defined in [models/model.base.ts:3](https://github.com/Microsoft/paris/blob/953918e/lib/models/model.base.ts#L3)*

___
<a id="id"></a>

###  id

**● id**: *`TId`*

*Overrides [ModelBase](_models_model_base_.modelbase.md).[id](_models_model_base_.modelbase.md#id)*

*Defined in [models/entity-model.base.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/models/entity-model.base.ts#L8)*

___

