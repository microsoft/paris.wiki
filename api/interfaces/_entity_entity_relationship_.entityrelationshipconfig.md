[wcdportal.paris](../README.md) > ["entity/entity-relationship"](../modules/_entity_entity_relationship_.md) > [EntityRelationshipConfig](../interfaces/_entity_entity_relationship_.entityrelationshipconfig.md)

# Interface: EntityRelationshipConfig

## Hierarchy

 `any`

**↳ EntityRelationshipConfig**

## Index

### Properties

* [allowedTypes](_entity_entity_relationship_.entityrelationshipconfig.md#allowedtypes)
* [dataEntity](_entity_entity_relationship_.entityrelationshipconfig.md#dataentity)
* [foreignKey](_entity_entity_relationship_.entityrelationshipconfig.md#foreignkey)
* [getRelationshipData](_entity_entity_relationship_.entityrelationshipconfig.md#getrelationshipdata)
* [sourceEntity](_entity_entity_relationship_.entityrelationshipconfig.md#sourceentity)

---

## Properties

<a id="allowedtypes"></a>

### `<Optional>` allowedTypes

**● allowedTypes**: *`Array`<[RelationshipType](../enums/_models_relationship_type_enum_.relationshiptype.md)>*

*Defined in [entity/entity-relationship.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship.ts#L11)*

___
<a id="dataentity"></a>

###  dataEntity

**● dataEntity**: *[DataEntityType](_entity_data_entity_base_.dataentitytype.md)*

*Defined in [entity/entity-relationship.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship.ts#L8)*

___
<a id="foreignkey"></a>

### `<Optional>` foreignKey

**● foreignKey**: *`string`*

*Defined in [entity/entity-relationship.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship.ts#L9)*

___
<a id="getrelationshipdata"></a>

### `<Optional>` getRelationshipData

**● getRelationshipData**: *`function`*

*Defined in [entity/entity-relationship.ts:10](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship.ts#L10)*

#### Type declaration
▸(item?: *[ModelBase](../classes/_models_model_base_.modelbase.md)*): `object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` item | [ModelBase](../classes/_models_model_base_.modelbase.md) |

**Returns:** `object`

___
<a id="sourceentity"></a>

###  sourceEntity

**● sourceEntity**: *[DataEntityType](_entity_data_entity_base_.dataentitytype.md)*

*Defined in [entity/entity-relationship.ts:7](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship.ts#L7)*

___

