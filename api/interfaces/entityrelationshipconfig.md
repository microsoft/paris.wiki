[wcdportal.paris](../README.md) > [EntityRelationshipConfig](../interfaces/entityrelationshipconfig.md)

# Interface: EntityRelationshipConfig

## Hierarchy

 `any`

**↳ EntityRelationshipConfig**

## Index

### Properties

* [allowedTypes](entityrelationshipconfig.md#allowedtypes)
* [dataEntity](entityrelationshipconfig.md#dataentity)
* [foreignKey](entityrelationshipconfig.md#foreignkey)
* [getRelationshipData](entityrelationshipconfig.md#getrelationshipdata)
* [sourceEntity](entityrelationshipconfig.md#sourceentity)

---

## Properties

<a id="allowedtypes"></a>

### `<Optional>` allowedTypes

**● allowedTypes**: *`Array`<[RelationshipType](../enums/relationshiptype.md)>*

*Defined in [entity/entity-relationship.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship.ts#L11)*

___
<a id="dataentity"></a>

###  dataEntity

**● dataEntity**: *[DataEntityType](dataentitytype.md)*

*Defined in [entity/entity-relationship.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship.ts#L8)*

___
<a id="foreignkey"></a>

### `<Optional>` foreignKey

**● foreignKey**: *`string`*

*Defined in [entity/entity-relationship.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship.ts#L9)*

___
<a id="getrelationshipdata"></a>

### `<Optional>` getRelationshipData

**● getRelationshipData**: *`function`*

*Defined in [entity/entity-relationship.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship.ts#L10)*

#### Type declaration
▸(item?: *[ModelBase](../classes/modelbase.md)*): `object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` item | [ModelBase](../classes/modelbase.md) |

**Returns:** `object`

___
<a id="sourceentity"></a>

###  sourceEntity

**● sourceEntity**: *[DataEntityType](dataentitytype.md)*

*Defined in [entity/entity-relationship.ts:7](https://github.com/Microsoft/paris/blob/cc829d5/lib/entity/entity-relationship.ts#L7)*

___

