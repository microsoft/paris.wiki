[wcdportal.paris](../README.md) > [EntityRelationshipRepositoryType](../interfaces/entityrelationshiprepositorytype.md)

# Interface: EntityRelationshipRepositoryType

## Type parameters
#### T :  [ModelBase](../classes/modelbase.md)
#### U :  [ModelBase](../classes/modelbase.md)
## Hierarchy

 [IEntityRelationshipRepositoryType](ientityrelationshiprepositorytype.md)

**↳ EntityRelationshipRepositoryType**

## Index

### Properties

* [allowedTypes](entityrelationshiprepositorytype.md#allowedtypes)
* [dataEntityType](entityrelationshiprepositorytype.md#dataentitytype)
* [relationshipConfig](entityrelationshiprepositorytype.md#relationshipconfig)
* [sourceEntityType](entityrelationshiprepositorytype.md#sourceentitytype)

---

## Properties

<a id="allowedtypes"></a>

### `<Optional>` allowedTypes

**● allowedTypes**: *`Array`<[RelationshipType](../enums/relationshiptype.md)>*

*Inherited from [IEntityRelationshipRepositoryType](ientityrelationshiprepositorytype.md).[allowedTypes](ientityrelationshiprepositorytype.md#allowedtypes)*

*Defined in [entity/entity-relationship-repository-type.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship-repository-type.ts#L16)*

___
<a id="dataentitytype"></a>

### `<Optional>` dataEntityType

**● dataEntityType**: *[DataEntityConstructor](dataentityconstructor.md)<`U`>*

*Overrides [IEntityRelationshipRepositoryType](ientityrelationshiprepositorytype.md).[dataEntityType](ientityrelationshiprepositorytype.md#dataentitytype)*

*Defined in [entity/entity-relationship-repository-type.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship-repository-type.ts#L8)*

___
<a id="relationshipconfig"></a>

### `<Optional>` relationshipConfig

**● relationshipConfig**: *[EntityRelationshipConfig](entityrelationshipconfig.md)*

*Overrides [IEntityRelationshipRepositoryType](ientityrelationshiprepositorytype.md).[relationshipConfig](ientityrelationshiprepositorytype.md#relationshipconfig)*

*Defined in [entity/entity-relationship-repository-type.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship-repository-type.ts#L9)*

___
<a id="sourceentitytype"></a>

### `<Optional>` sourceEntityType

**● sourceEntityType**: *[DataEntityConstructor](dataentityconstructor.md)<`T`>*

*Overrides [IEntityRelationshipRepositoryType](ientityrelationshiprepositorytype.md).[sourceEntityType](ientityrelationshiprepositorytype.md#sourceentitytype)*

*Defined in [entity/entity-relationship-repository-type.ts:7](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship-repository-type.ts#L7)*

___

