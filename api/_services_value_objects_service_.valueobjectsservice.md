[wcdportal.paris](../README.md) > ["services/value-objects.service"](../modules/_services_value_objects_service_.md) > [ValueObjectsService](../classes/_services_value_objects_service_.valueobjectsservice.md)

# Class: ValueObjectsService

## Hierarchy

 [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md)<[EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)>

**↳ ValueObjectsService**

## Index

### Properties

* [_allEntities](_services_value_objects_service_.valueobjectsservice.md#_allentities)
* [_allEntitiesByName](_services_value_objects_service_.valueobjectsservice.md#_allentitiesbyname)

### Accessors

* [allEntities](_services_value_objects_service_.valueobjectsservice.md#allentities)

### Methods

* [addEntity](_services_value_objects_service_.valueobjectsservice.md#addentity)
* [getEntityByName](_services_value_objects_service_.valueobjectsservice.md#getentitybyname)
* [getEntityByType](_services_value_objects_service_.valueobjectsservice.md#getentitybytype)

---

## Properties

<a id="_allentities"></a>

### `<Protected>` _allEntities

**● _allEntities**: *`Map`<[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md), [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)>* =  new Map

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[_allEntities](_services_entities_service_base_.entitiesservicebase.md#_allentities)*

*Defined in [services/entities.service.base.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L8)*

___
<a id="_allentitiesbyname"></a>

### `<Protected>` _allEntitiesByName

**● _allEntitiesByName**: *`Map`<`string`, [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)>* =  new Map

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[_allEntitiesByName](_services_entities_service_base_.entitiesservicebase.md#_allentitiesbyname)*

*Defined in [services/entities.service.base.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L9)*

___

## Accessors

<a id="allentities"></a>

###  allEntities

getallEntities(): `Array`<[EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)>

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[allEntities](_services_entities_service_base_.entitiesservicebase.md#allentities)*

*Defined in [services/entities.service.base.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L11)*

**Returns:** `Array`<[EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)>

___

## Methods

<a id="addentity"></a>

###  addEntity

▸ **addEntity**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*, entity: *[EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)*): [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[addEntity](_services_entities_service_base_.entitiesservicebase.md#addentity)*

*Defined in [services/entities.service.base.ts:23](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |
| entity | [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md) |

**Returns:** [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

___
<a id="getentitybyname"></a>

###  getEntityByName

▸ **getEntityByName**(entitySingularName: *`string`*): [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[getEntityByName](_services_entities_service_base_.entitiesservicebase.md#getentitybyname)*

*Defined in [services/entities.service.base.ts:19](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L19)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entitySingularName | `string` |

**Returns:** [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

___
<a id="getentitybytype"></a>

###  getEntityByType

▸ **getEntityByType**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*): [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[getEntityByType](_services_entities_service_base_.entitiesservicebase.md#getentitybytype)*

*Defined in [services/entities.service.base.ts:15](https://github.com/Microsoft/paris/blob/953918e/lib/services/entities.service.base.ts#L15)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |

**Returns:** [EntityConfigBase](_entity_entity_config_base_.entityconfigbase.md)

___

