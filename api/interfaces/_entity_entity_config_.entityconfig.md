[wcdportal.paris](../README.md) > ["entity/entity.config"](../modules/_entity_entity_config_.md) > [EntityConfig](../interfaces/_entity_entity_config_.entityconfig.md)

# Interface: EntityConfig

## Type parameters
#### TEntity :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### TRawData 
#### T 
#### TRawData 
## Hierarchy

 [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`, `TRawData`>

↳  [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md)<`TEntity`, `TRawData`>

**↳ EntityConfig**

## Implemented by

* [ModelEntity](../classes/_entity_entity_config_.modelentity.md)

## Index

### Properties

* [allItemsEndpoint](_entity_entity_config_.entityconfig.md#allitemsendpoint)
* [allItemsEndpointTrailingSlash](_entity_entity_config_.entityconfig.md#allitemsendpointtrailingslash)
* [allItemsProperty](_entity_entity_config_.entityconfig.md#allitemsproperty)
* [baseUrl](_entity_entity_config_.entityconfig.md#baseurl)
* [cache](_entity_entity_config_.entityconfig.md#cache)
* [endpoint](_entity_entity_config_.entityconfig.md#endpoint)
* [entityConstructor](_entity_entity_config_.entityconfig.md#entityconstructor)
* [fields](_entity_entity_config_.entityconfig.md#fields)
* [fieldsArray](_entity_entity_config_.entityconfig.md#fieldsarray)
* [fixedData](_entity_entity_config_.entityconfig.md#fixeddata)
* [getDefaultValue](_entity_entity_config_.entityconfig.md#getdefaultvalue)
* [getRemoveData](_entity_entity_config_.entityconfig.md#getremovedata)
* [getValueById](_entity_entity_config_.entityconfig.md#getvaluebyid)
* [hasValue](_entity_entity_config_.entityconfig.md#hasvalue)
* [idProperty](_entity_entity_config_.entityconfig.md#idproperty)
* [loadAll](_entity_entity_config_.entityconfig.md#loadall)
* [parseData](_entity_entity_config_.entityconfig.md#parsedata)
* [parseDataQuery](_entity_entity_config_.entityconfig.md#parsedataquery)
* [parseItemQuery](_entity_entity_config_.entityconfig.md#parseitemquery)
* [parseRemoveQuery](_entity_entity_config_.entityconfig.md#parseremovequery)
* [parseSaveItemsQuery](_entity_entity_config_.entityconfig.md#parsesaveitemsquery)
* [parseSaveQuery](_entity_entity_config_.entityconfig.md#parsesavequery)
* [pluralName](_entity_entity_config_.entityconfig.md#pluralname)
* [readonly](_entity_entity_config_.entityconfig.md#readonly)
* [saveMethod](_entity_entity_config_.entityconfig.md#savemethod)
* [separateArrayParams](_entity_entity_config_.entityconfig.md#separatearrayparams)
* [serializeItem](_entity_entity_config_.entityconfig.md#serializeitem)
* [singularName](_entity_entity_config_.entityconfig.md#singularname)
* [supportedEntityGetMethods](_entity_entity_config_.entityconfig.md#supportedentitygetmethods)
* [timeout](_entity_entity_config_.entityconfig.md#timeout)
* [values](_entity_entity_config_.entityconfig.md#values)

---

## Properties

<a id="allitemsendpoint"></a>

### `<Optional>` allItemsEndpoint

**● allItemsEndpoint**: *`string`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[allItemsEndpoint](_entity_entity_config_.entitybackendconfig.md#allitemsendpoint)*

*Defined in [entity/entity.config.ts:78](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L78)*

Normally, Paris follows the REST standard, and tries to fetch data for an Entity from the given endpoint + '/'. i.e: If endpoint === 'todo', querying the Entity would result in an HTTP GET from /api/todo/ However, if allItemsEndpoint is set to 'all', the HTTP GET would be from /api/todo/all.

___
<a id="allitemsendpointtrailingslash"></a>

### `<Optional>` allItemsEndpointTrailingSlash

**● allItemsEndpointTrailingSlash**: *`boolean`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[allItemsEndpointTrailingSlash](_entity_entity_config_.entitybackendconfig.md#allitemsendpointtrailingslash)*

*Defined in [entity/entity.config.ts:86](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L86)*

Normally, Paris follows the REST standard, and tries to fetch data for an Entity from the given endpoint + '/'. i.e: If endpoint === 'todo', querying the Entity would result in an HTTP GET from /api/todo/ However, if allItemsEndpointTrailingSlash is set to `false`, the trailing slash is removed and the HTTP GET would be from /api/todo.
*__default__*: true

___
<a id="allitemsproperty"></a>

### `<Optional>` allItemsProperty

**● allItemsProperty**: *`string`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[allItemsProperty](_entity_entity_config_.entitybackendconfig.md#allitemsproperty)*

*Defined in [entity/entity.config.ts:71](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L71)*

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

*Defined in [models/api-call-backend-config.interface.ts:9](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L9)*

___
<a id="cache"></a>

### `<Optional>` cache

**● cache**: * `boolean` &#124; [DataCacheSettings](_services_cache_.datacachesettings.md)<`T`>
*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[cache](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#cache)*

*Defined in [models/api-call-backend-config.interface.ts:8](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L8)*

___
<a id="endpoint"></a>

### `<Optional>` endpoint

**● endpoint**: *[EntityConfigFunctionOrValue](../modules/_entity_entity_config_.md#entityconfigfunctionorvalue)*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[endpoint](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#endpoint)*

*Defined in [models/api-call-backend-config.interface.ts:7](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L7)*

___
<a id="entityconstructor"></a>

### `<Optional>` entityConstructor

**● entityConstructor**: *[DataEntityConstructor](_entity_data_entity_base_.dataentityconstructor.md)<`TEntity`>*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[entityConstructor](_entity_entity_config_base_.ientityconfigbase.md#entityconstructor)*

*Defined in [entity/entity-config.base.ts:86](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L86)*

___
<a id="fields"></a>

### `<Optional>` fields

**● fields**: *[EntityFields](../modules/_entity_entity_fields_.md#entityfields)*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[fields](_entity_entity_config_base_.ientityconfigbase.md#fields)*

*Defined in [entity/entity-config.base.ts:78](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L78)*

___
<a id="fieldsarray"></a>

### `<Optional>` fieldsArray

**● fieldsArray**: *`Array`<[Field](_entity_entity_field_.field.md)>*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[fieldsArray](_entity_entity_config_base_.ientityconfigbase.md#fieldsarray)*

*Defined in [entity/entity-config.base.ts:82](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L82)*

___
<a id="fixeddata"></a>

### `<Optional>` fixedData

**● fixedData**: *`object`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[fixedData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#fixeddata)*

*Defined in [models/api-call-backend-config.interface.ts:10](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L10)*

#### Type declaration

[index: `string`]: `any`

___
<a id="getdefaultvalue"></a>

### `<Optional>` getDefaultValue

**● getDefaultValue**: *`function`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[getDefaultValue](_entity_entity_config_base_.ientityconfigbase.md#getdefaultvalue)*

*Defined in [entity/entity-config.base.ts:84](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L84)*

#### Type declaration
▸(): `TEntity`

**Returns:** `TEntity`

___
<a id="getremovedata"></a>

### `<Optional>` getRemoveData

**● getRemoveData**: *`function`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[getRemoveData](_entity_entity_config_.entitybackendconfig.md#getremovedata)*

*Defined in [entity/entity.config.ts:92](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L92)*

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
<a id="getvaluebyid"></a>

### `<Optional>` getValueById

**● getValueById**: *`function`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[getValueById](_entity_entity_config_base_.ientityconfigbase.md#getvaluebyid)*

*Defined in [entity/entity-config.base.ts:85](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L85)*

#### Type declaration
▸(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `TEntity`

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |

**Returns:** `TEntity`

___
<a id="hasvalue"></a>

### `<Optional>` hasValue

**● hasValue**: *`function`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[hasValue](_entity_entity_config_base_.ientityconfigbase.md#hasvalue)*

*Defined in [entity/entity-config.base.ts:83](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L83)*

#### Type declaration
▸(valueId: *[EntityId](../modules/_models_entity_id_type_.md#entityid)*): `boolean`

**Parameters:**

| Param | Type |
| ------ | ------ |
| valueId | [EntityId](../modules/_models_entity_id_type_.md#entityid) |

**Returns:** `boolean`

___
<a id="idproperty"></a>

### `<Optional>` idProperty

**● idProperty**: *`string`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[idProperty](_entity_entity_config_base_.ientityconfigbase.md#idproperty)*

*Defined in [entity/entity-config.base.ts:79](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L79)*

___
<a id="loadall"></a>

### `<Optional>` loadAll

**● loadAll**: *`boolean`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[loadAll](_entity_entity_config_.entitybackendconfig.md#loadall)*

*Defined in [entity/entity.config.ts:47](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L47)*

If true, all the Entity's items are fetched whenever any is needed, and then cached so subsequent requests are retrieved from cache rather than backend. This makes sense to use for Entities whose values are few and not expected to change, such as enums.
*__default__*: false

___
<a id="parsedata"></a>

### `<Optional>` parseData

**● parseData**: *`function`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[parseData](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#parsedata)*

*Defined in [models/api-call-backend-config.interface.ts:12](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L12)*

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

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[parseDataQuery](_entity_entity_config_.entitybackendconfig.md#parsedataquery)*

*Defined in [entity/entity.config.ts:99](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L99)*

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

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[parseItemQuery](_entity_entity_config_.entitybackendconfig.md#parseitemquery)*

*Defined in [entity/entity.config.ts:114](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L114)*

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

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[parseRemoveQuery](_entity_entity_config_.entitybackendconfig.md#parseremovequery)*

*Defined in [entity/entity.config.ts:133](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L133)*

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
<a id="parsesaveitemsquery"></a>

### `<Optional>` parseSaveItemsQuery

**● parseSaveItemsQuery**: *`function`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[parseSaveItemsQuery](_entity_entity_config_base_.ientityconfigbase.md#parsesaveitemsquery)*

*Defined in [entity/entity-config.base.ts:89](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L89)*

#### Type declaration
▸(items: *`Array`<`TEntity`>*, options?: *[HttpOptions](_services_http_service_.httpoptions.md)*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*): [HttpOptions](_services_http_service_.httpoptions.md)

**Parameters:**

| Param | Type |
| ------ | ------ |
| items | `Array`<`TEntity`> |
| `Optional` options | [HttpOptions](_services_http_service_.httpoptions.md) |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |

**Returns:** [HttpOptions](_services_http_service_.httpoptions.md)

___
<a id="parsesavequery"></a>

### `<Optional>` parseSaveQuery

**● parseSaveQuery**: *`function`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[parseSaveQuery](_entity_entity_config_.entitybackendconfig.md#parsesavequery)*

*Defined in [entity/entity.config.ts:124](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L124)*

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
<a id="pluralname"></a>

###  pluralName

**● pluralName**: *`string`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[pluralName](_entity_entity_config_base_.ientityconfigbase.md#pluralname)*

*Defined in [entity/entity-config.base.ts:77](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L77)*

___
<a id="readonly"></a>

### `<Optional>` readonly

**● readonly**: *`boolean`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[readonly](_entity_entity_config_base_.ientityconfigbase.md#readonly)*

*Defined in [entity/entity-config.base.ts:80](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L80)*

___
<a id="savemethod"></a>

### `<Optional>` saveMethod

**● saveMethod**: * `function` &#124; [RequestMethod](../modules/_services_http_service_.md#requestmethod)
*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[saveMethod](_entity_entity_config_.entitybackendconfig.md#savemethod)*

*Defined in [entity/entity.config.ts:140](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L140)*

Set the saveMethod of an Entity to determine the HTTP method to use in the request to the backend when saving an entity. Since this can be either a function or one of the `RequestMethod`s, the method can be either hardcoded for all `save` calls of this Entity, or determined at runtime for each call. For example, you might want to use POST instead of Paris' default PUT when updating an existing entity, or you might want to use PATCH instead.

___
<a id="separatearrayparams"></a>

### `<Optional>` separateArrayParams

**● separateArrayParams**: *`boolean`*

*Inherited from [ApiCallBackendConfigInterface](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md).[separateArrayParams](_models_api_call_backend_config_interface_.apicallbackendconfiginterface.md#separatearrayparams)*

*Defined in [models/api-call-backend-config.interface.ts:11](https://github.com/Microsoft/paris/blob/07738f6/lib/models/api-call-backend-config.interface.ts#L11)*

___
<a id="serializeitem"></a>

### `<Optional>` serializeItem

**● serializeItem**: *`function`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[serializeItem](_entity_entity_config_base_.ientityconfigbase.md#serializeitem)*

*Defined in [entity/entity-config.base.ts:87](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L87)*

#### Type declaration
▸(item: *`TEntity`*, serializedItem?: *`any`*, entity?: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`>*, config?: *[ParisConfig](_config_paris_config_.parisconfig.md)*, serializationData?: *`any`*): `TRawData`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TEntity` |
| `Optional` serializedItem | `any` |
| `Optional` entity | [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)<`TEntity`> |
| `Optional` config | [ParisConfig](_config_paris_config_.parisconfig.md) |
| `Optional` serializationData | `any` |

**Returns:** `TRawData`

___
<a id="singularname"></a>

###  singularName

**● singularName**: *`string`*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[singularName](_entity_entity_config_base_.ientityconfigbase.md#singularname)*

*Defined in [entity/entity-config.base.ts:76](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L76)*

___
<a id="supportedentitygetmethods"></a>

### `<Optional>` supportedEntityGetMethods

**● supportedEntityGetMethods**: *`Array`<[EntityGetMethod](../enums/_entity_entity_config_base_.entitygetmethod.md)>*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[supportedEntityGetMethods](_entity_entity_config_base_.ientityconfigbase.md#supportedentitygetmethods)*

*Defined in [entity/entity-config.base.ts:88](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L88)*

___
<a id="timeout"></a>

### `<Optional>` timeout

**● timeout**: *`number`*

*Inherited from [EntityBackendConfig](_entity_entity_config_.entitybackendconfig.md).[timeout](_entity_entity_config_.entitybackendconfig.md#timeout)*

*Defined in [entity/entity.config.ts:146](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity.config.ts#L146)*

If the HTTP request takes longer than this number (milliseconds), the request will fail with status 0.
*__default__*: 60000

___
<a id="values"></a>

### `<Optional>` values

**● values**: *`Array`<`TEntity`>*

*Inherited from [IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md).[values](_entity_entity_config_base_.ientityconfigbase.md#values)*

*Defined in [entity/entity-config.base.ts:81](https://github.com/Microsoft/paris/blob/07738f6/lib/entity/entity-config.base.ts#L81)*

___

