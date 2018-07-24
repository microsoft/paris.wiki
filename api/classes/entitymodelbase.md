[wcdportal.paris](../README.md) > [EntityModelBase](../classes/entitymodelbase.md)

# Class: EntityModelBase

## Type parameters
#### TId :  [EntityId](../#entityid)
#### TRawData 
## Hierarchy

 [ModelBase](modelbase.md)<`TRawData`>

**↳ EntityModelBase**

↳  [Todo](todo.md)

## Index

### Constructors

* [constructor](entitymodelbase.md#constructor)

### Properties

* [$parent](entitymodelbase.md#_parent)
* [id](entitymodelbase.md#id)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new EntityModelBase**(data: *[EntityModelConfigBase](../interfaces/entitymodelconfigbase.md)*): [EntityModelBase](entitymodelbase.md)

*Overrides [ModelBase](modelbase.md).[constructor](modelbase.md#constructor)*

*Defined in [models/entity-model.base.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/entity-model.base.ts#L8)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | [EntityModelConfigBase](../interfaces/entitymodelconfigbase.md) |

**Returns:** [EntityModelBase](entitymodelbase.md)

___

## Properties

<a id="_parent"></a>

### `<Optional>` $parent

**● $parent**: *[ModelBase](modelbase.md)*

*Inherited from [ModelBase](modelbase.md).[$parent](modelbase.md#_parent)*

*Defined in [models/model.base.ts:3](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/model.base.ts#L3)*

___
<a id="id"></a>

###  id

**● id**: *`TId`*

*Overrides [ModelBase](modelbase.md).[id](modelbase.md#id)*

*Defined in [models/entity-model.base.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/models/entity-model.base.ts#L8)*

___

