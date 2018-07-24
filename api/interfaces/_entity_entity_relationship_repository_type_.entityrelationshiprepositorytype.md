[wcdportal.paris](../README.md) > ["entity/entity-relationship-repository-type"](../modules/_entity_entity_relationship_repository_type_.md) > [EntityRelationshipRepositoryType](../interfaces/_entity_entity_relationship_repository_type_.entityrelationshiprepositorytype.md)

# Interface: EntityRelationshipRepositoryType

## Type parameters
#### T :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### U :  [ModelBase](../classes/_models_model_base_.modelbase.md)
## Hierarchy

 [IEntityRelationshipRepositoryType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md)

**↳ EntityRelationshipRepositoryType**

## Index

### Properties

* [allowedTypes](_entity_entity_relationship_repository_type_.entityrelationshiprepositorytype.md#allowedtypes)
* [dataEntityType](_entity_entity_relationship_repository_type_.entityrelationshiprepositorytype.md#dataentitytype)
* [relationshipConfig](_entity_entity_relationship_repository_type_.entityrelationshiprepositorytype.md#relationshipconfig)
* [sourceEntityType](_entity_entity_relationship_repository_type_.entityrelationshiprepositorytype.md#sourceentitytype)

---

## Properties

<a id="allowedtypes"></a>

### `<Optional>` allowedTypes

**● allowedTypes**: *`Array`<[RelationshipType](../enums/_models_relationship_type_enum_.relationshiptype.md)>*

*Inherited from [IEntityRelationshipRepositoryType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md).[allowedTypes](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md#allowedtypes)*

*Defined in [entity/entity-relationship-repository-type.ts:16](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship-repository-type.ts#L16)*

___
<a id="dataentitytype"></a>

### `<Optional>` dataEntityType

**● dataEntityType**: *[DataEntityConstructor](_entity_data_entity_base_.dataentityconstructor.md)<`U`>*

*Overrides [IEntityRelationshipRepositoryType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md).[dataEntityType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md#dataentitytype)*

*Defined in [entity/entity-relationship-repository-type.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship-repository-type.ts#L8)*

___
<a id="relationshipconfig"></a>

### `<Optional>` relationshipConfig

**● relationshipConfig**: *[EntityRelationshipConfig](_entity_entity_relationship_.entityrelationshipconfig.md)*

*Overrides [IEntityRelationshipRepositoryType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md).[relationshipConfig](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md#relationshipconfig)*

*Defined in [entity/entity-relationship-repository-type.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship-repository-type.ts#L9)*

___
<a id="sourceentitytype"></a>

### `<Optional>` sourceEntityType

**● sourceEntityType**: *[DataEntityConstructor](_entity_data_entity_base_.dataentityconstructor.md)<`T`>*

*Overrides [IEntityRelationshipRepositoryType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md).[sourceEntityType](_entity_entity_relationship_repository_type_.ientityrelationshiprepositorytype.md#sourceentitytype)*

*Defined in [entity/entity-relationship-repository-type.ts:7](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-relationship-repository-type.ts#L7)*

___

