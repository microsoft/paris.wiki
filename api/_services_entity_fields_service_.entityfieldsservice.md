[wcdportal.paris](../README.md) > ["services/entity-fields.service"](../modules/_services_entity_fields_service_.md) > [EntityFieldsService](../classes/_services_entity_fields_service_.entityfieldsservice.md)

# Class: EntityFieldsService

## Hierarchy

**EntityFieldsService**

## Index

### Properties

* [fields](_services_entity_fields_service_.entityfieldsservice.md#fields)

### Methods

* [addField](_services_entity_fields_service_.entityfieldsservice.md#addfield)
* [getDataTypeFields](_services_entity_fields_service_.entityfieldsservice.md#getdatatypefields)

---

## Properties

<a id="fields"></a>

### `<Protected>` fields

**● fields**: *`Map`<[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md), [EntityFields](../modules/_entity_entity_fields_.md#entityfields)>* =  new Map

*Defined in [services/entity-fields.service.ts:6](https://github.com/Microsoft/paris/blob/953918e/lib/services/entity-fields.service.ts#L6)*

___

## Methods

<a id="addfield"></a>

###  addField

▸ **addField**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*, field: *[Field](../interfaces/_entity_entity_field_.field.md)*): `void`

*Defined in [services/entity-fields.service.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/services/entity-fields.service.ts#L8)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |
| field | [Field](../interfaces/_entity_entity_field_.field.md) |

**Returns:** `void`

___
<a id="getdatatypefields"></a>

###  getDataTypeFields

▸ **getDataTypeFields**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*): [EntityFields](../modules/_entity_entity_fields_.md#entityfields)

*Defined in [services/entity-fields.service.ts:16](https://github.com/Microsoft/paris/blob/953918e/lib/services/entity-fields.service.ts#L16)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |

**Returns:** [EntityFields](../modules/_entity_entity_fields_.md#entityfields)

___

