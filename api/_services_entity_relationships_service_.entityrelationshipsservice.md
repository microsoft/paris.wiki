[wcdportal.paris](../README.md) > ["services/entity-relationships.service"](../modules/_services_entity_relationships_service_.md) > [EntityRelationshipsService](../classes/_services_entity_relationships_service_.entityrelationshipsservice.md)

# Class: EntityRelationshipsService

## Hierarchy

**EntityRelationshipsService**

## Index

### Properties

* [relationships](_services_entity_relationships_service_.entityrelationshipsservice.md#relationships)

### Methods

* [addRelationship](_services_entity_relationships_service_.entityrelationshipsservice.md#addrelationship)
* [getRelationship](_services_entity_relationships_service_.entityrelationshipsservice.md#getrelationship)

---

## Properties

<a id="relationships"></a>

### `<Protected>` relationships

**● relationships**: *`Map`<[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md), `Map`<[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md), [EntityRelationshipConfig](../interfaces/_entity_entity_relationship_.entityrelationshipconfig.md)>>* =  new Map

*Defined in [services/entity-relationships.service.ts:5](https://github.com/Microsoft/paris/blob/953918e/lib/services/entity-relationships.service.ts#L5)*

___

## Methods

<a id="addrelationship"></a>

###  addRelationship

▸ **addRelationship**(relationship: *[EntityRelationshipConfig](../interfaces/_entity_entity_relationship_.entityrelationshipconfig.md)*): `void`

*Defined in [services/entity-relationships.service.ts:7](https://github.com/Microsoft/paris/blob/953918e/lib/services/entity-relationships.service.ts#L7)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| relationship | [EntityRelationshipConfig](../interfaces/_entity_entity_relationship_.entityrelationshipconfig.md) |

**Returns:** `void`

___
<a id="getrelationship"></a>

###  getRelationship

▸ **getRelationship**(sourceDataType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*, dataType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*): [EntityRelationshipConfig](../interfaces/_entity_entity_relationship_.entityrelationshipconfig.md)

*Defined in [services/entity-relationships.service.ts:23](https://github.com/Microsoft/paris/blob/953918e/lib/services/entity-relationships.service.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| sourceDataType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |
| dataType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |

**Returns:** [EntityRelationshipConfig](../interfaces/_entity_entity_relationship_.entityrelationshipconfig.md)

___

