[wcdportal.paris](../README.md) > ["repository/readonly-repository"](../modules/_repository_readonly_repository_.md) > [ReadonlyRepository](../classes/_repository_readonly_repository_.readonlyrepository.md)

# Class: ReadonlyRepository

## Type parameters
#### TEntity :  [ModelBase](_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData 
## Hierarchy

**ReadonlyRepository**

↳  [Repository](_repository_repository_.repository.md)

↳  [RelationshipRepository](_repository_relationship_repository_.relationshiprepository.md)

## Implements

* [IReadonlyRepository](../interfaces/_repository_repository_interface_.ireadonlyrepository.md)<`TEntity`>

## Index

### Constructors

* [constructor](_repository_readonly_repository_.readonlyrepository.md#constructor)

### Properties

* [_allItems$](_repository_readonly_repository_.readonlyrepository.md#_allitems_)
* [_allItemsSubject$](_repository_readonly_repository_.readonlyrepository.md#_allitemssubject_)
* [_allValues](_repository_readonly_repository_.readonlyrepository.md#_allvalues)
* [_allValuesMap](_repository_readonly_repository_.readonlyrepository.md#_allvaluesmap)
* [_cache](_repository_readonly_repository_.readonlyrepository.md#_cache)
* [_errorSubject$](_repository_readonly_repository_.readonlyrepository.md#_errorsubject_)
* [config](_repository_readonly_repository_.readonlyrepository.md#config)
* [dataStore](_repository_readonly_repository_.readonlyrepository.md#datastore)
* [entity](_repository_readonly_repository_.readonlyrepository.md#entity)
* [entityBackendConfig](_repository_readonly_repository_.readonlyrepository.md#entitybackendconfig)
* [entityConstructor](_repository_readonly_repository_.readonlyrepository.md#entityconstructor)
* [error$](_repository_readonly_repository_.readonlyrepository.md#error_)
* [paris](_repository_readonly_repository_.readonlyrepository.md#paris)

### Accessors

* [allItems$](_repository_readonly_repository_.readonlyrepository.md#allitems_)
* [cache](_repository_readonly_repository_.readonlyrepository.md#cache)
* [endpointName](_repository_readonly_repository_.readonlyrepository.md#endpointname)

### Methods

* [clearAllValues](_repository_readonly_repository_.readonlyrepository.md#clearallvalues)
* [clearCache](_repository_readonly_repository_.readonlyrepository.md#clearcache)
* [createItem](_repository_readonly_repository_.readonlyrepository.md#createitem)
* [createNewItem](_repository_readonly_repository_.readonlyrepository.md#createnewitem)
* [emitEntityHttpErrorEvent](_repository_readonly_repository_.readonlyrepository.md#emitentityhttperrorevent)
* [getBaseUrl](_repository_readonly_repository_.readonlyrepository.md#getbaseurl)
* [getEndpointUrl](_repository_readonly_repository_.readonlyrepository.md#getendpointurl)
* [getItemById](_repository_readonly_repository_.readonlyrepository.md#getitembyid)
* [query](_repository_readonly_repository_.readonlyrepository.md#query)
* [queryItem](_repository_readonly_repository_.readonlyrepository.md#queryitem)
* [serializeItem](_repository_readonly_repository_.readonlyrepository.md#serializeitem)
* [setAllItems](_repository_readonly_repository_.readonlyrepository.md#setallitems)
* [getModelData](_repository_readonly_repository_.readonlyrepository.md#getmodeldata)
* [serializeItem](_repository_readonly_repository_.readonlyrepository.md#serializeitem-1)
* [validateItem](_repository_readonly_repository_.readonlyrepository.md#validateitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ReadonlyRepository**(entity: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, entityBackendConfig: *[EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md)<`TEntity`, `TRawData`>*, config: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*, dataStore: *[DataStoreService](_services_data_store_service_.datastoreservice.md)*, paris: *[Paris](_services_paris_.paris.md)*): [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md)

*Defined in [repository/readonly-repository.ts:31](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L31)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |
| entityBackendConfig | [EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md)<`TEntity`, `TRawData`> |
| config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`> |
| dataStore | [DataStoreService](_services_data_store_service_.datastoreservice.md) |
| paris | [Paris](_services_paris_.paris.md) |

**Returns:** [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md)

___

## Properties

<a id="_allitems_"></a>

### `<Protected>` _allItems$

**● _allItems$**: *`Observable`<`Array`<`TEntity`>>*

*Defined in [repository/readonly-repository.ts:43](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L43)*

___
<a id="_allitemssubject_"></a>

### `<Protected>` _allItemsSubject$

**● _allItemsSubject$**: *`Subject`<`Array`<`TEntity`>>*

*Defined in [repository/readonly-repository.ts:47](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L47)*

___
<a id="_allvalues"></a>

### `<Protected>` _allValues

**● _allValues**: *`Array`<`TEntity`>*

*Defined in [repository/readonly-repository.ts:44](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L44)*

___
<a id="_allvaluesmap"></a>

### `<Protected>` _allValuesMap

**● _allValuesMap**: *`Map`<`string`, `TEntity`>*

*Defined in [repository/readonly-repository.ts:45](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L45)*

___
<a id="_cache"></a>

### `<Protected>` _cache

**● _cache**: *[DataCache](_services_cache_.datacache.md)<`TEntity`>*

*Defined in [repository/readonly-repository.ts:46](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L46)*

___
<a id="_errorsubject_"></a>

### `<Protected>` _errorSubject$

**● _errorSubject$**: *`Subject`<[EntityErrorEvent](../interfaces/_events_entity_error_event_.entityerrorevent.md)>*

*Defined in [repository/readonly-repository.ts:30](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L30)*

___
<a id="config"></a>

### `<Protected>` config

**● config**: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*

*Defined in [repository/readonly-repository.ts:35](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L35)*

___
<a id="datastore"></a>

### `<Protected>` dataStore

**● dataStore**: *[DataStoreService](_services_data_store_service_.datastoreservice.md)*

*Defined in [repository/readonly-repository.ts:37](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L37)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*

*Implementation of [IReadonlyRepository](../interfaces/_repository_repository_interface_.ireadonlyrepository.md).[entity](../interfaces/_repository_repository_interface_.ireadonlyrepository.md#entity)*

*Defined in [repository/readonly-repository.ts:33](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L33)*

___
<a id="entitybackendconfig"></a>

###  entityBackendConfig

**● entityBackendConfig**: *[EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md)<`TEntity`, `TRawData`>*

*Defined in [repository/readonly-repository.ts:34](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L34)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*

*Defined in [repository/readonly-repository.ts:36](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L36)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/_events_entity_error_event_.entityerrorevent.md)>*

*Defined in [repository/readonly-repository.ts:31](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L31)*

___
<a id="paris"></a>

### `<Protected>` paris

**● paris**: *[Paris](_services_paris_.paris.md)*

*Defined in [repository/readonly-repository.ts:38](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L38)*

___

## Accessors

<a id="allitems_"></a>

###  allItems$

getallItems$(): `Observable`<`Array`<`TEntity`>>

*Defined in [repository/readonly-repository.ts:56](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L56)*

**Returns:** `Observable`<`Array`<`TEntity`>>

___
<a id="cache"></a>

### `<Protected>` cache

getcache(): [DataCache](_services_cache_.datacache.md)<`TEntity`>

*Defined in [repository/readonly-repository.ts:66](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L66)*

**Returns:** [DataCache](_services_cache_.datacache.md)<`TEntity`>

___
<a id="endpointname"></a>

###  endpointName

getendpointName(): `string`

*Defined in [repository/readonly-repository.ts:74](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L74)*

**Returns:** `string`

___

## Methods

<a id="clearallvalues"></a>

###  clearAllValues

▸ **clearAllValues**(): `void`

*Defined in [repository/readonly-repository.ts:161](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L161)*

**Returns:** `void`

___
<a id="clearcache"></a>

###  clearCache

▸ **clearCache**(): `void`

*Defined in [repository/readonly-repository.ts:157](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L157)*

**Returns:** `void`

___
<a id="createitem"></a>

###  createItem

▸ **createItem**(rawData: *`TRawData`*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`TEntity`>

*Defined in [repository/readonly-repository.ts:108](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L108)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| rawData | `TRawData` | - |
| `Default value` options | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  { allowCache: true, availability: DataAvailability.available } |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |

**Returns:** `Observable`<`TEntity`>

___
<a id="createnewitem"></a>

###  createNewItem

▸ **createNewItem**(): `TEntity`

*Defined in [repository/readonly-repository.ts:96](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L96)*

**Returns:** `TEntity`

___
<a id="emitentityhttperrorevent"></a>

### `<Protected>` emitEntityHttpErrorEvent

▸ **emitEntityHttpErrorEvent**(err: *`AjaxError`*): `void`

*Defined in [repository/readonly-repository.ts:487](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L487)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| err | `AjaxError` |

**Returns:** `void`

___
<a id="getbaseurl"></a>

### `<Protected>` getBaseUrl

▸ **getBaseUrl**(query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `string`

*Defined in [repository/readonly-repository.ts:49](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L49)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) |

**Returns:** `string`

___
<a id="getendpointurl"></a>

###  getEndpointUrl

▸ **getEndpointUrl**(query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `string`

*Defined in [repository/readonly-repository.ts:78](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L78)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

▸ **getItemById**(itemId: * `string` &#124; `number`*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, params?: *`object`*): `Observable`<`TEntity`>

*Defined in [repository/readonly-repository.ts:165](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L165)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| itemId |  `string` &#124; `number`| - |
| `Default value` options | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |
| `Optional` params | `object` | - |

**Returns:** `Observable`<`TEntity`>

___
<a id="query"></a>

###  query

▸ **query**(query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`TEntity`>>

*Defined in [repository/readonly-repository.ts:112](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L112)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`TEntity`>>

___
<a id="queryitem"></a>

###  queryItem

▸ **queryItem**(query: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<`TEntity`>

*Defined in [repository/readonly-repository.ts:119](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L119)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<`TEntity`>

___
<a id="serializeitem"></a>

###  serializeItem

▸ **serializeItem**(item: *`TEntity`*, serializationData?: *`any`*): `TRawData`

*Defined in [repository/readonly-repository.ts:225](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L225)*

Creates a JSON object that can be saved to server, with the reverse logic of getItemModelData

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `TEntity` |  - |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="setallitems"></a>

### `<Protected>` setAllItems

▸ **setAllItems**(): `Observable`<`Array`<`TEntity`>>

*Defined in [repository/readonly-repository.ts:82](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L82)*

**Returns:** `Observable`<`Array`<`TEntity`>>

___
<a id="getmodeldata"></a>

### `<Static>` getModelData

▸ **getModelData**T,TRawData(rawData: *`TRawData`*, entity: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, config: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, paris: *[Paris](_services_paris_.paris.md)*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`T`>

*Defined in [repository/readonly-repository.ts:241](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L241)*

Populates the item dataset with any sub @model. For example, if an ID is found for a property whose type is an entity, the property's value will be an instance of that entity, for the ID, not the ID.

**Type parameters:**

#### T :  [ModelBase](_models_model_base_.modelbase.md)
#### TRawData :  `any`
**Parameters:**

| Param | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| rawData | `TRawData` | - |  - |
| entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) | - |  - |
| config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) | - |  - |
| paris | [Paris](_services_paris_.paris.md) | - |  - |
| `Default value` options | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |  - |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |

**Returns:** `Observable`<`T`>

___
<a id="serializeitem-1"></a>

### `<Static>` serializeItem

▸ **serializeItem**TRawData(item: *`__type`*, entity: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, paris: *[Paris](_services_paris_.paris.md)*, serializationData?: *`any`*): `TRawData`

*Defined in [repository/readonly-repository.ts:443](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L443)*

Serializes an object value

**Type parameters:**

#### TRawData :  `any`
**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `__type` |  - |
| entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |
| paris | [Paris](_services_paris_.paris.md) |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="validateitem"></a>

### `<Static>` validateItem

▸ **validateItem**(item: *`__type`*, entity: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*): `boolean`

*Defined in [repository/readonly-repository.ts:427](https://github.com/Microsoft/paris/blob/953918e/lib/repository/readonly-repository.ts#L427)*

Validates that the specified item is valid, according to the requirements of the entity (or value object) it belongs to. Meaning, that it can be used as data for creating an instance of T.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `__type` |  - |
| entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |  - |

**Returns:** `boolean`

___

