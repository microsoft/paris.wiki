[wcdportal.paris](../README.md) > ["entity/entity.config"](../modules/_entity_entity_config_.md) > [EntityBackendConfig](../interfaces/_entity_entity_config_.entitybackendconfig.md)

# Interface: EntityBackendConfig

## Type parameters
#### TEntity :  [ModelBase](../classes/_models_model_base_.modelbase.md)<`TRawData`>
#### TRawData 
#### T 
#### TRawData 
## Hierarchy

 [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md)

**↳ EntityBackendConfig**

↳  [EntityConfig](_entity_entity_config_.entityconfig.md)

## Index

### Properties

* [allItemsEndpoint](_entity_entity_config_.entitybackendconfig.md#allitemsendpoint)
* [allItemsEndpointTrailingSlash](_entity_entity_config_.entitybackendconfig.md#allitemsendpointtrailingslash)
* [allItemsProperty](_entity_entity_config_.entitybackendconfig.md#allitemsproperty)
* [baseUrl](_entity_entity_config_.entitybackendconfig.md#baseurl)
* [cache](_entity_entity_config_.entitybackendconfig.md#cache)
* [endpoint](_entity_entity_config_.entitybackendconfig.md#endpoint)
* [fixedData](_entity_entity_config_.entitybackendconfig.md#fixeddata)
* [getRemoveData](_entity_entity_config_.entitybackendconfig.md#getremovedata)
* [loadAll](_entity_entity_config_.entitybackendconfig.md#loadall)
* [parseData](_entity_entity_config_.entitybackendconfig.md#parsedata)
* [parseDataQuery](_entity_entity_config_.entitybackendconfig.md#parsedataquery)
* [parseItemQuery](_entity_entity_config_.entitybackendconfig.md#parseitemquery)
* [parseRemoveQuery](_entity_entity_config_.entitybackendconfig.md#parseremovequery)
* [parseSaveQuery](_entity_entity_config_.entitybackendconfig.md#parsesavequery)
* [saveMethod](_entity_entity_config_.entitybackendconfig.md#savemethod)
* [separateArrayParams](_entity_entity_config_.entitybackendconfig.md#separatearrayparams)
* [timeout](_entity_entity_config_.entitybackendconfig.md#timeout)

---

## Properties

<a id="allitemsendpoint"></a>

### `<Optional>` allItemsEndpoint

**● allItemsEndpoint**: *`string`*

*Defined in [entity/entity.config.ts:78](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L78)*

Normally, Paris follows the REST standard, and tries to fetch data for an Entity from the given endpoint + '/'. i.e: If endpoint === 'todo', querying the Entity would result in an HTTP GET from /api/todo/ However, if allItemsEndpoint is set to 'all', the HTTP GET would be from /api/todo/all.

___
<a id="allitemsendpointtrailingslash"></a>

### `<Optional>` allItemsEndpointTrailingSlash

**● allItemsEndpointTrailingSlash**: *`boolean`*

*Defined in [entity/entity.config.ts:86](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L86)*

Normally, Paris follows the REST standard, and tries to fetch data for an Entity from the given endpoint + '/'. i.e: If endpoint === 'todo', querying the Entity would result in an HTTP GET from /api/todo/ However, if allItemsEndpointTrailingSlash is set to `false`, the trailing slash is removed and the HTTP GET would be from /api/todo.
*__default__*: true

___
<a id="allitemsproperty"></a>

### `<Optional>` allItemsProperty

**● allItemsProperty**: *`string`*

*Defined in [entity/entity.config.ts:71](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L71)*

When fetching multiple items, Paris expects in the response either an array or an object with an 'items' property, that has an array value. allItemsProperty can be specified for changing the default 'items' property to whatever your response contains.
*__example__*: Without allItemsProperty, the data returned from querying your API would have to be either an array or: { "items": \[...\] }

However, if we set allItemsProperty like this: { "allItemsProperty": "results" }

Then Paris will expect the data to be: { "results: \[...\] }

*__default__*: 'items'

___
<a id="baseurl"></a>

### `<Optional>` baseUrl

**● baseUrl**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[baseUrl](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#baseurl)*

*Defined in [models/api-call-backend-config.interface.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/models/api-call-backend-config.interface.ts#L9)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [DataCacheSettings](_services_cache_.datacachesettings.md)<`T`>
*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[cache](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#cache)*

*Defined in [models/api-call-backend-config.interface.ts:8](https://github.com/Microsoft/paris/blob/953918e/lib/models/api-call-backend-config.interface.ts#L8)*

___
<a id="endpoint"></a>

### `<Optional>` endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[endpoint](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#endpoint)*

*Defined in [models/api-call-backend-config.interface.ts:7](https://github.com/Microsoft/paris/blob/953918e/lib/models/api-call-backend-config.interface.ts#L7)*

___
<a id="fixeddata"></a>

### `<Optional>` fixedData

**● fixedData**: *`object`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[fixedData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#fixeddata)*

*Defined in [models/api-call-backend-config.interface.ts:10](https://github.com/Microsoft/paris/blob/953918e/lib/models/api-call-backend-config.interface.ts#L10)*

#### Type declaration

[index: `string`]: `any`

___
<a id="getremovedata"></a>

### `<Optional>` getRemoveData

**● getRemoveData**: *`function`*

*Defined in [entity/entity.config.ts:92](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L92)*

A function that returns data to send in the request body when `DELETE`ing entities (by using repository.remove).
*__param__*: The entities that are removed.

#### Type declaration
▸(items: *`Array`<`TEntity`>*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |

**Returns:** `any`

___
<a id="loadall"></a>

### `<Optional>` loadAll

**● loadAll**: *`boolean`*

*Defined in [entity/entity.config.ts:47](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L47)*

If true, all the Entity's items are fetched whenever any is needed, and then cached so subsequent requests are retrieved from cache rather than backend. This makes sense to use for Entities whose values are few and not expected to change, such as enums.
*__default__*: false

___
<a id="parsedata"></a>

### `<Optional>` parseData

**● parseData**: *`function`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[parseData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#parsedata)*

*Defined in [models/api-call-backend-config.interface.ts:12](https://github.com/Microsoft/paris/blob/953918e/lib/models/api-call-backend-config.interface.ts#L12)*

#### Type declaration
▸(data: *`TRawData`*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, query?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `T`

**Parameters:**

| Param | Type |
| ------ | ------ |
| data | `TRawData` |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `T`

___
<a id="parsedataquery"></a>

### `<Optional>` parseDataQuery

**● parseDataQuery**: *`function`*

*Defined in [entity/entity.config.ts:99](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L99)*

When a `query` is performed, a `DataQuery` object can be specified with options for the query. `parseDataQuery` receives that DataQuery object and allows to modify it, so Paris can send to the API what it expects.
*__param__*: 

#### Type declaration
▸(dataQuery: *[DataQuery](_dataset_data_query_.dataquery.md)*): `object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| dataQuery | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `object`

___
<a id="parseitemquery"></a>

### `<Optional>` parseItemQuery

**● parseItemQuery**: *`function`*

*Defined in [entity/entity.config.ts:114](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L114)*

When getting an Entity from backend (when calling repository.getItemById), Paris follows the REST standard and fetches it by GET from /{the Entity's endpoint}/{ID}. `parseItemQuery` allows to specify a different URL. This is useful if your API doesn't follow the REST standard.
*__example__*: Fetching an entity by specifying the ID in a query param rather than as a folder parseItemQuery: itemId => `/todo?id=${itemId}`

*__param__*: 

*__param__*: 

*__param__*: 

*__param__*: 

*__returns__*: 

#### Type declaration
▸(itemId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, params?: *`object`*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md) |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` params | `object` |

**Returns:** `string`

___
<a id="parseremovequery"></a>

### `<Optional>` parseRemoveQuery

**● parseRemoveQuery**: *`function`*

*Defined in [entity/entity.config.ts:133](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L133)*

Similar to `parseDataQuery`, but for a `remove` call, rather than `getItemById`. Use it to specify the URL to use when removing entities.
*__param__*: 

*__param__*: 

*__param__*: 

*__returns__*: 

#### Type declaration
▸(items: *`Array`<`TEntity`>*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md) |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |

**Returns:** `string`

___
<a id="parsesavequery"></a>

### `<Optional>` parseSaveQuery

**● parseSaveQuery**: *`function`*

*Defined in [entity/entity.config.ts:124](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L124)*

Similar to `parseDataQuery`, but for a `save` call, rather than `getItemById`. Use it to specify the URL to use when creating or updating an Entity.
*__param__*: 

*__param__*: 

*__param__*: 

*__param__*: 

*__returns__*: 

#### Type declaration
▸(item: *`TEntity`*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, options?: *[HttpOptions](_services_http_service_.httpoptions.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md) |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` options | [HttpOptions](_services_http_service_.httpoptions.md) |

**Returns:** `string`

___
<a id="savemethod"></a>

### `<Optional>` saveMethod

**● saveMethod**: * `function` &#124; [RequestMethod](../modules/_services_http_service_.md#requestmethod)
*

*Defined in [entity/entity.config.ts:140](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L140)*

Set the saveMethod of an Entity to determine the HTTP method to use in the request to the backend when saving an entity. Since this can be either a function or one of the `RequestMethod`s, the method can be either hardcoded for all `save` calls of this Entity, or determined at runtime for each call. For example, you might want to use POST instead of Paris' default PUT when updating an existing entity, or you might want to use PATCH instead.

___
<a id="separatearrayparams"></a>

### `<Optional>` separateArrayParams

**● separateArrayParams**: *`boolean`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[separateArrayParams](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#separatearrayparams)*

*Defined in [models/api-call-backend-config.interface.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/models/api-call-backend-config.interface.ts#L11)*

___
<a id="timeout"></a>

### `<Optional>` timeout

**● timeout**: *`number`*

*Defined in [entity/entity.config.ts:146](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity.config.ts#L146)*

If the HTTP request takes longer than this number (milliseconds), the request will fail with status 0.
*__default__*: 60000

___

