[wcdportal.paris](../README.md) > ["services/entities.service"](../modules/_services_entities_service_.md) > [EntitiesService](../classes/_services_entities_service_.entitiesservice.md)

# Class: EntitiesService

## Hierarchy

 [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md)<[ModelEntity](_entity_entity_config_.modelentity.md)>

**↳ EntitiesService**

## Index

### Properties

* [_allEntities](_services_entities_service_.entitiesservice.md#_allentities)
* [_allEntitiesByName](_services_entities_service_.entitiesservice.md#_allentitiesbyname)

### Accessors

* [allEntities](_services_entities_service_.entitiesservice.md#allentities)

### Methods

* [addEntity](_services_entities_service_.entitiesservice.md#addentity)
* [getEntityByName](_services_entities_service_.entitiesservice.md#getentitybyname)
* [getEntityByType](_services_entities_service_.entitiesservice.md#getentitybytype)

---

## Properties

<a id="_allentities"></a>

### `<Protected>` _allEntities

**● _allEntities**: *`Map`<[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md), [ModelEntity](_entity_entity_config_.modelentity.md)>* =  new Map

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[_allEntities](_services_entities_service_base_.entitiesservicebase.md#_allentities)*

*Defined in [services/entities.service.base.ts:8](https://github.com/Microsoft/paris/blob/07738f6/lib/services/entities.service.base.ts#L8)*

___
<a id="_allentitiesbyname"></a>

### `<Protected>` _allEntitiesByName

**● _allEntitiesByName**: *`Map`<`string`, [ModelEntity](_entity_entity_config_.modelentity.md)>* =  new Map

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[_allEntitiesByName](_services_entities_service_base_.entitiesservicebase.md#_allentitiesbyname)*

*Defined in [services/entities.service.base.ts:9](https://github.com/Microsoft/paris/blob/07738f6/lib/services/entities.service.base.ts#L9)*

___

## Accessors

<a id="allentities"></a>

###  allEntities

getallEntities(): `Array`<[ModelEntity](_entity_entity_config_.modelentity.md)>

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[allEntities](_services_entities_service_base_.entitiesservicebase.md#allentities)*

*Defined in [services/entities.service.base.ts:11](https://github.com/Microsoft/paris/blob/07738f6/lib/services/entities.service.base.ts#L11)*

**Returns:** `Array`<[ModelEntity](_entity_entity_config_.modelentity.md)>

___

## Methods

<a id="addentity"></a>

###  addEntity

▸ **addEntity**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*, entity: *[ModelEntity](_entity_entity_config_.modelentity.md)*): [ModelEntity](_entity_entity_config_.modelentity.md)

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[addEntity](_services_entities_service_base_.entitiesservicebase.md#addentity)*

*Defined in [services/entities.service.base.ts:23](https://github.com/Microsoft/paris/blob/07738f6/lib/services/entities.service.base.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |
| entity | [ModelEntity](_entity_entity_config_.modelentity.md) |

**Returns:** [ModelEntity](_entity_entity_config_.modelentity.md)

___
<a id="getentitybyname"></a>

###  getEntityByName

▸ **getEntityByName**(entitySingularName: *`string`*): [ModelEntity](_entity_entity_config_.modelentity.md)

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[getEntityByName](_services_entities_service_base_.entitiesservicebase.md#getentitybyname)*

*Defined in [services/entities.service.base.ts:19](https://github.com/Microsoft/paris/blob/07738f6/lib/services/entities.service.base.ts#L19)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entitySingularName | `string` |

**Returns:** [ModelEntity](_entity_entity_config_.modelentity.md)

___
<a id="getentitybytype"></a>

###  getEntityByType

▸ **getEntityByType**(dataEntityType: *[DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md)*): [ModelEntity](_entity_entity_config_.modelentity.md)

*Inherited from [EntitiesServiceBase](_services_entities_service_base_.entitiesservicebase.md).[getEntityByType](_services_entities_service_base_.entitiesservicebase.md#getentitybytype)*

*Defined in [services/entities.service.base.ts:15](https://github.com/Microsoft/paris/blob/07738f6/lib/services/entities.service.base.ts#L15)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/_entity_data_entity_base_.dataentitytype.md) |

**Returns:** [ModelEntity](_entity_entity_config_.modelentity.md)

___

