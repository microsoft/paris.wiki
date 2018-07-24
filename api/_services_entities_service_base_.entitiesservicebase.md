[wcdportal.paris](../README.md) > ["services/entities.service.base"](../modules/_services_entities_service_base_.md) > [EntitiesServiceBase](../classes/_services_entities_service_base_.entitiesservicebase.md)

# Class: EntitiesServiceBase

## Type parameters
#### T :  [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)
## Hierarchy

**EntitiesServiceBase**

↳  [EntitiesService](_services_entities_service_.entitiesservice.md)

↳  [ValueObjectsService](_services_value_objects_service_.valueobjectsservice.md)

## Index

### Properties

* [_allEntities](_services_entities_service_base_.entitiesservicebase.md#_allentities)
* [_allEntitiesByName](_services_entities_service_base_.entitiesservicebase.md#_allentitiesbyname)

### Accessors

* [allEntities](_services_entities_service_base_.entitiesservicebase.md#allentities)

### Methods

* [addEntity](_services_entities_service_base_.entitiesservicebase.md#addentity)
* [getEntityByName](_services_entities_service_base_.entitiesservicebase.md#getentitybyname)
* [getEntityByType](_services_entities_service_base_.entitiesservicebase.md#getentitybytype)

---

## Properties

<a id="_allentities"></a>

### `<Protected>` _allEntities

**● _allEntities**: *`Map`<[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md), `T`>* =  new Map

*Defined in [services/entities.service.base.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L8)*

___
<a id="_allentitiesbyname"></a>

### `<Protected>` _allEntitiesByName

**● _allEntitiesByName**: *`Map`<`string`, `T`>* =  new Map

*Defined in [services/entities.service.base.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L9)*

___

## Accessors

<a id="allentities"></a>

###  allEntities

getallEntities(): `Array`<`T`>

*Defined in [services/entities.service.base.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L11)*

**Returns:** `Array`<`T`>

___

## Methods

<a id="addentity"></a>

###  addEntity

▸ **addEntity**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*, entity: *`T`*): `T`

*Defined in [services/entities.service.base.ts:23](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |
| entity | `T` |

**Returns:** `T`

___
<a id="getentitybyname"></a>

###  getEntityByName

▸ **getEntityByName**(entitySingularName: *`string`*): `T`

*Defined in [services/entities.service.base.ts:19](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L19)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entitySingularName | `string` |

**Returns:** `T`

___
<a id="getentitybytype"></a>

###  getEntityByType

▸ **getEntityByType**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*): `T`

*Defined in [services/entities.service.base.ts:15](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L15)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |

**Returns:** `T`

___

