[wcdportal.paris](../README.md) > ["repository/repository"](../modules/_repository_repository_.md) > [Repository](../classes/_repository_repository_.repository.md)

# Class: Repository_old

## Type parameters
#### T :  [ModelBase](_models_model_base_.modelbase.md)
#### TRawData 
## Hierarchy

 [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md)<`T`>

**↳ Repository**

## Implements

* [IReadonlyRepository](../interfaces/_repository_repository_interface_.ireadonlyrepository.md)<`T`>
* [IRepository](../interfaces/_repository_repository_interface_.irepository.md)<`T`>

## Index

### Constructors

* [constructor](_repository_repository_.repository.md#constructor)

### Properties

* [_allItems$](_repository_repository_.repository.md#_allitems_)
* [_allItemsSubject$](_repository_repository_.repository.md#_allitemssubject_)
* [_allValues](_repository_repository_.repository.md#_allvalues)
* [_allValuesMap](_repository_repository_.repository.md#_allvaluesmap)
* [_cache](_repository_repository_.repository.md#_cache)
* [_errorSubject$](_repository_repository_.repository.md#_errorsubject_)
* [config](_repository_repository_.repository.md#config)
* [dataStore](_repository_repository_.repository.md#datastore)
* [entity](_repository_repository_.repository.md#entity)
* [entityBackendConfig](_repository_repository_.repository.md#entitybackendconfig)
* [entityConstructor](_repository_repository_.repository.md#entityconstructor)
* [error$](_repository_repository_.repository.md#error_)
* [paris](_repository_repository_.repository.md#paris)
* [remove$](_repository_repository_.repository.md#remove_)
* [save$](_repository_repository_.repository.md#save_)

### Accessors

* [allItems$](_repository_repository_.repository.md#allitems_)
* [cache](_repository_repository_.repository.md#cache)
* [endpointName](_repository_repository_.repository.md#endpointname)

### Methods

* [clearAllValues](_repository_repository_.repository.md#clearallvalues)
* [clearCache](_repository_repository_.repository.md#clearcache)
* [createItem](_repository_repository_.repository.md#createitem)
* [createNewItem](_repository_repository_.repository.md#createnewitem)
* [emitEntityHttpErrorEvent](_repository_repository_.repository.md#emitentityhttperrorevent)
* [getBaseUrl](_repository_repository_.repository.md#getbaseurl)
* [getEndpointUrl](_repository_repository_.repository.md#getendpointurl)
* [getItemById](_repository_repository_.repository.md#getitembyid)
* [query](_repository_repository_.repository.md#query)
* [queryItem](_repository_repository_.repository.md#queryitem)
* [remove](_repository_repository_.repository.md#remove)
* [removeItem](_repository_repository_.repository.md#removeitem)
* [save](_repository_repository_.repository.md#save)
* [saveItems](_repository_repository_.repository.md#saveitems)
* [serializeItem](_repository_repository_.repository.md#serializeitem)
* [setAllItems](_repository_repository_.repository.md#setallitems)
* [getModelData](_repository_repository_.repository.md#getmodeldata)
* [serializeItem](_repository_repository_.repository.md#serializeitem-1)
* [validateItem](_repository_repository_.repository.md#validateitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Repository**(entity: *[EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md)<`T`>*, config: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, dataStore: *[DataStoreService](_services_data_store_service_.datastoreservice.md)*, paris: *[Paris](_services_paris_.paris.md)*): [Repository](_repository_repository_.repository.md)

*Overrides [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[constructor](_repository_readonly_repository_.readonlyrepository.md#constructor)*

*Defined in [repository/repository.ts:25](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L25)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entity | [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md)<`T`> |
| config | [ParisConfig](../interfaces/_config_paris_config_.parisconfig.md) |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> |
| dataStore | [DataStoreService](_services_data_store_service_.datastoreservice.md) |
| paris | [Paris](_services_paris_.paris.md) |

**Returns:** [Repository](_repository_repository_.repository.md)

___

## Properties

<a id="_allitems_"></a>

### `<Protected>` _allItems$

**● _allItems$**: *`Observable`<`Array`<`T`>>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[_allItems$](_repository_readonly_repository_.readonlyrepository.md#_allitems_)*

*Defined in [repository/readonly-repository.ts:43](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L43)*

___
<a id="_allitemssubject_"></a>

### `<Protected>` _allItemsSubject$

**● _allItemsSubject$**: *`Subject`<`Array`<`T`>>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[_allItemsSubject$](_repository_readonly_repository_.readonlyrepository.md#_allitemssubject_)*

*Defined in [repository/readonly-repository.ts:47](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L47)*

___
<a id="_allvalues"></a>

### `<Protected>` _allValues

**● _allValues**: *`Array`<`T`>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[_allValues](_repository_readonly_repository_.readonlyrepository.md#_allvalues)*

*Defined in [repository/readonly-repository.ts:44](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L44)*

___
<a id="_allvaluesmap"></a>

### `<Protected>` _allValuesMap

**● _allValuesMap**: *`Map`<`string`, `T`>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[_allValuesMap](_repository_readonly_repository_.readonlyrepository.md#_allvaluesmap)*

*Defined in [repository/readonly-repository.ts:45](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L45)*

___
<a id="_cache"></a>

### `<Protected>` _cache

**● _cache**: *[DataCache](_services_cache_.datacache.md)<`T`>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[_cache](_repository_readonly_repository_.readonlyrepository.md#_cache)*

*Defined in [repository/readonly-repository.ts:46](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L46)*

___
<a id="_errorsubject_"></a>

### `<Protected>` _errorSubject$

**● _errorSubject$**: *`Subject`<[EntityErrorEvent](../interfaces/_events_entity_error_event_.entityerrorevent.md)>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[_errorSubject$](_repository_readonly_repository_.readonlyrepository.md#_errorsubject_)*

*Defined in [repository/readonly-repository.ts:30](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L30)*

___
<a id="config"></a>

### `<Protected>` config

**● config**: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[config](_repository_readonly_repository_.readonlyrepository.md#config)*

*Defined in [repository/readonly-repository.ts:35](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L35)*

___
<a id="datastore"></a>

### `<Protected>` dataStore

**● dataStore**: *[DataStoreService](_services_data_store_service_.datastoreservice.md)*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[dataStore](_repository_readonly_repository_.readonlyrepository.md#datastore)*

*Defined in [repository/readonly-repository.ts:37](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L37)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*

*Implementation of [IRepository](../interfaces/_repository_repository_interface_.irepository.md).[entity](../interfaces/_repository_repository_interface_.irepository.md#entity)*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[entity](_repository_readonly_repository_.readonlyrepository.md#entity)*

*Defined in [repository/readonly-repository.ts:33](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L33)*

___
<a id="entitybackendconfig"></a>

###  entityBackendConfig

**● entityBackendConfig**: *[EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md)<`T`, `TRawData`>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[entityBackendConfig](_repository_readonly_repository_.readonlyrepository.md#entitybackendconfig)*

*Defined in [repository/readonly-repository.ts:34](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L34)*

___
<a id="entityconstructor"></a>

###  entityConstructor

**● entityConstructor**: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[entityConstructor](_repository_readonly_repository_.readonlyrepository.md#entityconstructor)*

*Defined in [repository/readonly-repository.ts:36](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L36)*

___
<a id="error_"></a>

###  error$

**● error$**: *`Observable`<[EntityErrorEvent](../interfaces/_events_entity_error_event_.entityerrorevent.md)>*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[error$](_repository_readonly_repository_.readonlyrepository.md#error_)*

*Defined in [repository/readonly-repository.ts:31](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L31)*

___
<a id="paris"></a>

### `<Protected>` paris

**● paris**: *[Paris](_services_paris_.paris.md)*

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[paris](_repository_readonly_repository_.readonlyrepository.md#paris)*

*Defined in [repository/readonly-repository.ts:38](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L38)*

___
<a id="remove_"></a>

###  remove$

**● remove$**: *`Observable`<[RemoveEntitiesEvent](../interfaces/_events_remove_entities_event_.removeentitiesevent.md)>*

*Defined in [repository/repository.ts:22](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L22)*

___
<a id="save_"></a>

###  save$

**● save$**: *`Observable`<[SaveEntityEvent](../interfaces/_events_save_entity_event_.saveentityevent.md)>*

*Defined in [repository/repository.ts:21](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L21)*

___

## Accessors

<a id="allitems_"></a>

###  allItems$

getallItems$(): `Observable`<`Array`<`T`>>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[allItems$](_repository_readonly_repository_.readonlyrepository.md#allitems_)*

*Defined in [repository/readonly-repository.ts:56](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L56)*

**Returns:** `Observable`<`Array`<`T`>>

___
<a id="cache"></a>

### `<Protected>` cache

getcache(): [DataCache](_services_cache_.datacache.md)<`T`>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[cache](_repository_readonly_repository_.readonlyrepository.md#cache)*

*Defined in [repository/readonly-repository.ts:66](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L66)*

**Returns:** [DataCache](_services_cache_.datacache.md)<`T`>

___
<a id="endpointname"></a>

###  endpointName

getendpointName(): `string`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[endpointName](_repository_readonly_repository_.readonlyrepository.md#endpointname)*

*Defined in [repository/readonly-repository.ts:74](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L74)*

**Returns:** `string`

___

## Methods

<a id="clearallvalues"></a>

###  clearAllValues

▸ **clearAllValues**(): `void`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[clearAllValues](_repository_readonly_repository_.readonlyrepository.md#clearallvalues)*

*Defined in [repository/readonly-repository.ts:161](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L161)*

**Returns:** `void`

___
<a id="clearcache"></a>

###  clearCache

▸ **clearCache**(): `void`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[clearCache](_repository_readonly_repository_.readonlyrepository.md#clearcache)*

*Defined in [repository/readonly-repository.ts:157](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L157)*

**Returns:** `void`

___
<a id="createitem"></a>

###  createItem

▸ **createItem**(rawData: *`TRawData`*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`T`>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[createItem](_repository_readonly_repository_.readonlyrepository.md#createitem)*

*Defined in [repository/readonly-repository.ts:108](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L108)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| rawData | `TRawData` | - |
| `Default value` options | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  { allowCache: true, availability: DataAvailability.available } |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |

**Returns:** `Observable`<`T`>

___
<a id="createnewitem"></a>

###  createNewItem

▸ **createNewItem**(): `T`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[createNewItem](_repository_readonly_repository_.readonlyrepository.md#createnewitem)*

*Defined in [repository/readonly-repository.ts:96](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L96)*

**Returns:** `T`

___
<a id="emitentityhttperrorevent"></a>

### `<Protected>` emitEntityHttpErrorEvent

▸ **emitEntityHttpErrorEvent**(err: *`AjaxError`*): `void`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[emitEntityHttpErrorEvent](_repository_readonly_repository_.readonlyrepository.md#emitentityhttperrorevent)*

*Defined in [repository/readonly-repository.ts:487](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L487)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| err | `AjaxError` |

**Returns:** `void`

___
<a id="getbaseurl"></a>

### `<Protected>` getBaseUrl

▸ **getBaseUrl**(query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `string`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[getBaseUrl](_repository_readonly_repository_.readonlyrepository.md#getbaseurl)*

*Defined in [repository/readonly-repository.ts:49](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L49)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) |

**Returns:** `string`

___
<a id="getendpointurl"></a>

###  getEndpointUrl

▸ **getEndpointUrl**(query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `string`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[getEndpointUrl](_repository_readonly_repository_.readonlyrepository.md#getendpointurl)*

*Defined in [repository/readonly-repository.ts:78](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L78)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

▸ **getItemById**(itemId: * `string` &#124; `number`*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, params?: *`object`*): `Observable`<`T`>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[getItemById](_repository_readonly_repository_.readonlyrepository.md#getitembyid)*

*Defined in [repository/readonly-repository.ts:165](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L165)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| itemId |  `string` &#124; `number`| - |
| `Default value` options | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |
| `Optional` params | `object` | - |

**Returns:** `Observable`<`T`>

___
<a id="query"></a>

###  query

▸ **query**(query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[query](_repository_readonly_repository_.readonlyrepository.md#query)*

*Defined in [repository/readonly-repository.ts:112](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L112)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

___
<a id="queryitem"></a>

###  queryItem

▸ **queryItem**(query: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*): `Observable`<`T`>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[queryItem](_repository_readonly_repository_.readonlyrepository.md#queryitem)*

*Defined in [repository/readonly-repository.ts:119](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L119)*

**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |

**Returns:** `Observable`<`T`>

___
<a id="remove"></a>

###  remove

▸ **remove**(items: *`Array`<`T`>*, options?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*): `Observable`<`Array`<`T`>>

*Defined in [repository/repository.ts:201](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L201)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`T`> |
| `Optional` options | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |

**Returns:** `Observable`<`Array`<`T`>>

___
<a id="removeitem"></a>

###  removeItem

▸ **removeItem**(item: *`T`*, options?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*): `Observable`<`T`>

*Defined in [repository/repository.ts:159](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L159)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `T` |
| `Optional` options | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |

**Returns:** `Observable`<`T`>

___
<a id="save"></a>

###  save

▸ **save**(item: *`T`*, options?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*, serializationData?: *`any`*): `Observable`<`T`>

*Defined in [repository/repository.ts:51](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L51)*

Saves an entity to the server

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `T` |  - |
| `Optional` options | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |
| `Optional` serializationData | `any` |  Any data to pass to serialize or serializeItem |

**Returns:** `Observable`<`T`>

___
<a id="saveitems"></a>

###  saveItems

▸ **saveItems**(items: *`Array`<`T`>*, options?: *[HttpOptions](../interfaces/_services_http_service_.httpoptions.md)*): `Observable`<`Array`<`T`>>

*Defined in [repository/repository.ts:94](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/repository.ts#L94)*

Saves multiple items to the server, all at once

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| items | `Array`<`T`> |  - |
| `Optional` options | [HttpOptions](../interfaces/_services_http_service_.httpoptions.md) |

**Returns:** `Observable`<`Array`<`T`>>

___
<a id="serializeitem"></a>

###  serializeItem

▸ **serializeItem**(item: *`T`*, serializationData?: *`any`*): `TRawData`

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[serializeItem](_repository_readonly_repository_.readonlyrepository.md#serializeitem)*

*Defined in [repository/readonly-repository.ts:225](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L225)*

Creates a JSON object that can be saved to server, with the reverse logic of getItemModelData

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `T` |  - |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="setallitems"></a>

### `<Protected>` setAllItems

▸ **setAllItems**(): `Observable`<`Array`<`T`>>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[setAllItems](_repository_readonly_repository_.readonlyrepository.md#setallitems)*

*Defined in [repository/readonly-repository.ts:82](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L82)*

**Returns:** `Observable`<`Array`<`T`>>

___
<a id="getmodeldata"></a>

### `<Static>` getModelData

▸ **getModelData**T,TRawData(rawData: *`TRawData`*, entity: *[IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md)*, config: *[ParisConfig](../interfaces/_config_paris_config_.parisconfig.md)*, paris: *[Paris](_services_paris_.paris.md)*, options?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`T`>

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[getModelData](_repository_readonly_repository_.readonlyrepository.md#getmodeldata)*

*Defined in [repository/readonly-repository.ts:241](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L241)*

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

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[serializeItem](_repository_readonly_repository_.readonlyrepository.md#serializeitem-1)*

*Defined in [repository/readonly-repository.ts:443](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L443)*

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

*Inherited from [ReadonlyRepository](_repository_readonly_repository_.readonlyrepository.md).[validateItem](_repository_readonly_repository_.readonlyrepository.md#validateitem)*

*Defined in [repository/readonly-repository.ts:427](https://github.com/Microsoft/paris/blob/679e87d/lib/repository/readonly-repository.ts#L427)*

Validates that the specified item is valid, according to the requirements of the entity (or value object) it belongs to. Meaning, that it can be used as data for creating an instance of T.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| item | `__type` |  - |
| entity | [IEntityConfigBase](../interfaces/_entity_entity_config_base_.ientityconfigbase.md) |  - |

**Returns:** `boolean`

___

