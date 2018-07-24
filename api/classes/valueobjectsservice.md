[wcdportal.paris](../README.md) > [ValueObjectsService](../classes/valueobjectsservice.md)

# Class: ValueObjectsService

## Hierarchy

 [EntitiesServiceBase](entitiesservicebase.md)<[EntityConfigBase](entityconfigbase.md)>

**↳ ValueObjectsService**

## Index

### Accessors

* [allEntities](valueobjectsservice.md#allentities)

### Methods

* [addEntity](valueobjectsservice.md#addentity)
* [getEntityByName](valueobjectsservice.md#getentitybyname)
* [getEntityByType](valueobjectsservice.md#getentitybytype)

---

## Accessors

<a id="allentities"></a>

###  allEntities

getallEntities(): `Array`<[EntityConfigBase](entityconfigbase.md)>

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[allEntities](entitiesservicebase.md#allentities)*

*Defined in [services/entities.service.base.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L11)*

**Returns:** `Array`<[EntityConfigBase](entityconfigbase.md)>

___

## Methods

<a id="addentity"></a>

###  addEntity

▸ **addEntity**(dataEntityType: *[DataEntityType](../interfaces/dataentitytype.md)*, entity: *[EntityConfigBase](entityconfigbase.md)*): [EntityConfigBase](entityconfigbase.md)

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[addEntity](entitiesservicebase.md#addentity)*

*Defined in [services/entities.service.base.ts:23](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L23)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/dataentitytype.md) |
| entity | [EntityConfigBase](entityconfigbase.md) |

**Returns:** [EntityConfigBase](entityconfigbase.md)

___
<a id="getentitybyname"></a>

###  getEntityByName

▸ **getEntityByName**(entitySingularName: *`string`*): [EntityConfigBase](entityconfigbase.md)

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[getEntityByName](entitiesservicebase.md#getentitybyname)*

*Defined in [services/entities.service.base.ts:19](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L19)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entitySingularName | `string` |

**Returns:** [EntityConfigBase](entityconfigbase.md)

___
<a id="getentitybytype"></a>

###  getEntityByType

▸ **getEntityByType**(dataEntityType: *[DataEntityType](../interfaces/dataentitytype.md)*): [EntityConfigBase](entityconfigbase.md)

*Inherited from [EntitiesServiceBase](entitiesservicebase.md).[getEntityByType](entitiesservicebase.md#getentitybytype)*

*Defined in [services/entities.service.base.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/services/entities.service.base.ts#L15)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataEntityType | [DataEntityType](../interfaces/dataentitytype.md) |

**Returns:** [EntityConfigBase](entityconfigbase.md)

___

