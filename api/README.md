
Paris
=====

Paris is a TypeScript library for implementing Domain-Driven Design in web apps.

Contributing
------------

This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit [https://cla.microsoft.com](https://cla.microsoft.com).

When you submit a pull request, a CLA-bot will automatically determine whether you need to provide a CLA and decorate the PR appropriately (e.g., label, comment). Simply follow the instructions provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

Usage
-----

First, define an Entity:

```typescript
@Entity({
    singularName: "Todo Item",
    pluralName: "Todo Items",
    endpoint: "todo/items"
})
export class TodoItem extends EntityModelBase{
    @EntityField()
    text:string;

    @EntityField()
    time:Date;
}
```

The above defines an Entity, which can be used to query the todo/items server endpoint, like this:

```typescript
const paris = new Paris();
paris.getItemById(TodoItem, 1).subscribe((todoItem:TodoItem) => {
    console.log("Todo item with ID 1: ", todoItem);
});
```

## Index

### Enumerations

* [DataAvailability](enums/dataavailability.md)
* [DataQuerySortDirection](enums/dataquerysortdirection.md)
* [EntityErrorTypes](enums/entityerrortypes.md)
* [EntityGetMethod](enums/entitygetmethod.md)
* [RelationshipType](enums/relationshiptype.md)

### Classes

* [ApiCallModel](classes/apicallmodel.md)
* [DataCache](classes/datacache.md)
* [DataStoreService](classes/datastoreservice.md)
* [DataTransformersService](classes/datatransformersservice.md)
* [EntitiesService](classes/entitiesservice.md)
* [EntitiesServiceBase](classes/entitiesservicebase.md)
* [EntityConfigBase](classes/entityconfigbase.md)
* [EntityFieldsService](classes/entityfieldsservice.md)
* [EntityModelBase](classes/entitymodelbase.md)
* [EntityRelationshipsService](classes/entityrelationshipsservice.md)
* [ErrorsService](classes/errorsservice.md)
* [Http](classes/http.md)
* [Immutability](classes/immutability.md)
* [ModelBase](classes/modelbase.md)
* [ModelEntity](classes/modelentity.md)
* [Paris](classes/paris.md)
* [ReadonlyRepository](classes/readonlyrepository.md)
* [RelationshipRepository](classes/relationshiprepository.md)
* [Repository](classes/repository.md)
* [Todo](classes/todo.md)
* [ValueObjectsService](classes/valueobjectsservice.md)

### Interfaces

* [ApiCallBackendConfigInterface](interfaces/apicallbackendconfiginterface.md)
* [ApiCallConfig](interfaces/apicallconfig.md)
* [ApiCallType](interfaces/apicalltype.md)
* [DataCacheSettings](interfaces/datacachesettings.md)
* [DataEntityConstructor](interfaces/dataentityconstructor.md)
* [DataEntityType](interfaces/dataentitytype.md)
* [DataOptions](interfaces/dataoptions.md)
* [DataQuery](interfaces/dataquery.md)
* [DataQuerySortField](interfaces/dataquerysortfield.md)
* [DataSet](interfaces/dataset.md)
* [DataTransformer](interfaces/datatransformer.md)
* [EntityBackendConfig](interfaces/entitybackendconfig.md)
* [EntityConfig](interfaces/entityconfig.md)
* [EntityErrorEvent](interfaces/entityerrorevent.md)
* [EntityEvent](interfaces/entityevent.md)
* [EntityModelConfigBase](interfaces/entitymodelconfigbase.md)
* [EntityRelationshipConfig](interfaces/entityrelationshipconfig.md)
* [EntityRelationshipRepositoryType](interfaces/entityrelationshiprepositorytype.md)
* [Field](interfaces/field.md)
* [FieldConfig](interfaces/fieldconfig.md)
* [HttpOptions](interfaces/httpoptions.md)
* [IEntityConfigBase](interfaces/ientityconfigbase.md)
* [IEntityRelationshipRepositoryType](interfaces/ientityrelationshiprepositorytype.md)
* [IReadonlyRepository](interfaces/ireadonlyrepository.md)
* [IRelationshipRepository](interfaces/irelationshiprepository.md)
* [IRepository](interfaces/irepository.md)
* [ModelEntityCacheConfig](interfaces/modelentitycacheconfig.md)
* [ParisConfig](interfaces/parisconfig.md)
* [RemoveEntitiesEvent](interfaces/removeentitiesevent.md)
* [RequestData](interfaces/requestdata.md)
* [SaveEntityEvent](interfaces/saveentityevent.md)
* [SaveItems](interfaces/saveitems.md)

### Type aliases

* [DataSetOptionsSort](#datasetoptionssort)
* [EntityConfigFunctionOrValue](#entityconfigfunctionorvalue)
* [EntityFieldConfigFunctionOrValue](#entityfieldconfigfunctionorvalue)
* [EntityFields](#entityfields)
* [EntityId](#entityid)
* [Index](#index)
* [ModelPropertyValue](#modelpropertyvalue)
* [RequestMethod](#requestmethod)
* [UrlParams](#urlparams)

### Variables

* [DEFAULT_RELATIONSHIP_TYPES](#default_relationship_types)
* [DEFAULT_TIMEOUT](#default_timeout)
* [DEFAULT_VALUE_ID](#default_value_id)
* [FIELD_DATA_SELF](#field_data_self)
* [entitiesService](#entitiesservice)
* [entityFieldsService](#entityfieldsservice)
* [entityRelationshipsService](#entityrelationshipsservice)
* [expect](#expect)
* [transformers](#transformers)
* [transformersMap](#transformersmap)
* [valueObjectsService](#valueobjectsservice)

### Functions

* [ApiCall](#apicall)
* [Entity](#entity)
* [EntityField](#entityfield)
* [EntityRelationship](#entityrelationship)
* [ValueObject](#valueobject)
* [modelArray](#modelarray)
* [modelItem](#modelitem)
* [queryToHttpOptions](#querytohttpoptions)
* [rawDataToDataSet](#rawdatatodataset)

### Object literals

* [defaultConfig](#defaultconfig)
* [defaultDataOptions](#defaultdataoptions)

---

## Type aliases

<a id="datasetoptionssort"></a>

###  DataSetOptionsSort

**ΤDataSetOptionsSort**: *`Array`<[DataQuerySortField](interfaces/dataquerysortfield.md)>*

*Defined in [dataset/data-query-sort.ts:1](https://github.com/Microsoft/paris/blob/d161fde/lib/dataset/data-query-sort.ts#L1)*

___
<a id="entityconfigfunctionorvalue"></a>

###  EntityConfigFunctionOrValue

**ΤEntityConfigFunctionOrValue**: * `function` &#124; `string`
*

*Defined in [entity/entity.config.ts:154](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity.config.ts#L154)*

___
<a id="entityfieldconfigfunctionorvalue"></a>

###  EntityFieldConfigFunctionOrValue

**ΤEntityFieldConfigFunctionOrValue**: * `function` &#124; `string`
*

*Defined in [entity/entity-field.config.ts:141](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity-field.config.ts#L141)*

___
<a id="entityfields"></a>

###  EntityFields

**ΤEntityFields**: *`Map`<`string`, [Field](interfaces/field.md)>*

*Defined in [entity/entity-fields.ts:3](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity-fields.ts#L3)*

___
<a id="entityid"></a>

###  EntityId

**ΤEntityId**: * `string` &#124; `number`
*

*Defined in [models/entity-id.type.ts:1](https://github.com/Microsoft/paris/blob/d161fde/lib/models/entity-id.type.ts#L1)*

___
<a id="index"></a>

###  Index

**ΤIndex**: *`object`*

*Defined in [models/index.ts:1](https://github.com/Microsoft/paris/blob/d161fde/lib/models/index.ts#L1)*

#### Type declaration

[index: `string`]: `any`

___
<a id="modelpropertyvalue"></a>

###  ModelPropertyValue

**ΤModelPropertyValue**: *`object`*

*Defined in [repository/readonly-repository.ts:565](https://github.com/Microsoft/paris/blob/d161fde/lib/repository/readonly-repository.ts#L565)*

#### Type declaration

[property: `string`]:  [ModelBase](classes/modelbase.md) &#124; `Array`<[ModelBase](classes/modelbase.md)>

___
<a id="requestmethod"></a>

###  RequestMethod

**ΤRequestMethod**: * "GET" &#124; "POST" &#124; "PUT" &#124; "PATCH" &#124; "DELETE"
*

*Defined in [services/http.service.ts:6](https://github.com/Microsoft/paris/blob/d161fde/lib/services/http.service.ts#L6)*

___
<a id="urlparams"></a>

###  UrlParams

**ΤUrlParams**: *`object`*

*Defined in [services/http.service.ts:108](https://github.com/Microsoft/paris/blob/d161fde/lib/services/http.service.ts#L108)*

#### Type declaration

[index: `string`]: `any`

___

## Variables

<a id="default_relationship_types"></a>

### `<Const>` DEFAULT_RELATIONSHIP_TYPES

**● DEFAULT_RELATIONSHIP_TYPES**: *[RelationshipType](enums/relationshiptype.md)[]* =  [RelationshipType.OneToMany, RelationshipType.OneToOne]

*Defined in [repository/relationship-repository.ts:18](https://github.com/Microsoft/paris/blob/d161fde/lib/repository/relationship-repository.ts#L18)*

___
<a id="default_timeout"></a>

### `<Const>` DEFAULT_TIMEOUT

**● DEFAULT_TIMEOUT**: *`60000`* = 60000

*Defined in [services/http.service.ts:7](https://github.com/Microsoft/paris/blob/d161fde/lib/services/http.service.ts#L7)*

___
<a id="default_value_id"></a>

### `<Const>` DEFAULT_VALUE_ID

**● DEFAULT_VALUE_ID**: *"__default"* = "__default"

*Defined in [entity/entity-config.base.ts:10](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity-config.base.ts#L10)*

___
<a id="field_data_self"></a>

### `<Const>` FIELD_DATA_SELF

**● FIELD_DATA_SELF**: *"__self"* = "__self"

*Defined in [entity/entity-field.config.ts:140](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity-field.config.ts#L140)*

___
<a id="entitiesservice"></a>

### `<Let>` entitiesService

**● entitiesService**: *[EntitiesService](classes/entitiesservice.md)* =  new EntitiesService()

*Defined in [services/entities.service.ts:6](https://github.com/Microsoft/paris/blob/d161fde/lib/services/entities.service.ts#L6)*

___
<a id="entityfieldsservice"></a>

### `<Const>` entityFieldsService

**● entityFieldsService**: *[EntityFieldsService](classes/entityfieldsservice.md)* =  new EntityFieldsService

*Defined in [services/entity-fields.service.ts:21](https://github.com/Microsoft/paris/blob/d161fde/lib/services/entity-fields.service.ts#L21)*

___
<a id="entityrelationshipsservice"></a>

### `<Const>` entityRelationshipsService

**● entityRelationshipsService**: *[EntityRelationshipsService](classes/entityrelationshipsservice.md)* =  new EntityRelationshipsService

*Defined in [services/entity-relationships.service.ts:32](https://github.com/Microsoft/paris/blob/d161fde/lib/services/entity-relationships.service.ts#L32)*

___
<a id="expect"></a>

### `<Const>` expect

**● expect**: *`ExpectStatic`* =  chai.expect

*Defined in [services/paris.spec.ts:12](https://github.com/Microsoft/paris/blob/d161fde/lib/services/paris.spec.ts#L12)*

___
<a id="transformers"></a>

### `<Const>` transformers

**● transformers**: *`Array`<[DataTransformer](interfaces/datatransformer.md)>* =  [
	{
		type: Date,
		parse: (dateValue:string) => new Date(dateValue),
		serialize: (date:Date) => date ? date.toISOString() : null
	},
	{
		type: RegExp,
		parse: (pattern:string) => new RegExp(pattern),
		serialize: (regExp:RegExp) => regExp ? regExp.toString().match(/^\/(.*)\/$/)[1] : null
	}
]

*Defined in [services/data-transformers.service.ts:1](https://github.com/Microsoft/paris/blob/d161fde/lib/services/data-transformers.service.ts#L1)*

___
<a id="transformersmap"></a>

### `<Const>` transformersMap

**● transformersMap**: *`Map`<`Function`, [DataTransformer](interfaces/datatransformer.md)>* =  new Map

*Defined in [services/data-transformers.service.ts:14](https://github.com/Microsoft/paris/blob/d161fde/lib/services/data-transformers.service.ts#L14)*

___
<a id="valueobjectsservice"></a>

### `<Let>` valueObjectsService

**● valueObjectsService**: *[ValueObjectsService](classes/valueobjectsservice.md)* =  new ValueObjectsService

*Defined in [services/value-objects.service.ts:6](https://github.com/Microsoft/paris/blob/d161fde/lib/services/value-objects.service.ts#L6)*

___

## Functions

<a id="apicall"></a>

###  ApiCall

▸ **ApiCall**(config: *[ApiCallConfig](interfaces/apicallconfig.md)*): `(Anonymous function)`

*Defined in [entity/api-call.decorator.ts:3](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/api-call.decorator.ts#L3)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [ApiCallConfig](interfaces/apicallconfig.md) |

**Returns:** `(Anonymous function)`

___
<a id="entity"></a>

###  Entity

▸ **Entity**<TEntity,TRawData,TId>(config: *[EntityConfig](interfaces/entityconfig.md)<`TEntity`, `TRawData`>*): `(Anonymous function)`

*Defined in [entity/entity.decorator.ts:8](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity.decorator.ts#L8)*

**Type parameters:**

#### TEntity :  [EntityModelBase](classes/entitymodelbase.md)<`TId`, `TRawData`>
#### TRawData 
#### TId :  [EntityId](#entityid)
**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [EntityConfig](interfaces/entityconfig.md)<`TEntity`, `TRawData`> |

**Returns:** `(Anonymous function)`

___
<a id="entityfield"></a>

###  EntityField

▸ **EntityField**(fieldConfig?: *[FieldConfig](interfaces/fieldconfig.md)*): `PropertyDecorator`

*Defined in [entity/entity-field.decorator.ts:12](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity-field.decorator.ts#L12)*

All properties of models (Entity/ValueObject) that should be handled by Paris should be decorated with `EntityField`. When Paris creates an instance of a model, it maps the raw data arrived from backend to class properties, through EntityFields.

**Parameters:**

| Param | Type | Description |
| ------ | ------ | ------ |
| `Optional` fieldConfig | [FieldConfig](interfaces/fieldconfig.md) |   |

**Returns:** `PropertyDecorator`

___
<a id="entityrelationship"></a>

###  EntityRelationship

▸ **EntityRelationship**(entityRelationshipConfig: *[EntityRelationshipConfig](interfaces/entityrelationshipconfig.md)*): `(Anonymous function)`

*Defined in [entity/entity-relationship.decorator.ts:4](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/entity-relationship.decorator.ts#L4)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| entityRelationshipConfig | [EntityRelationshipConfig](interfaces/entityrelationshipconfig.md) |

**Returns:** `(Anonymous function)`

___
<a id="valueobject"></a>

###  ValueObject

▸ **ValueObject**(config: *[IEntityConfigBase](interfaces/ientityconfigbase.md)*): `(Anonymous function)`

*Defined in [entity/value-object.decorator.ts:5](https://github.com/Microsoft/paris/blob/d161fde/lib/entity/value-object.decorator.ts#L5)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| config | [IEntityConfigBase](interfaces/ientityconfigbase.md) |

**Returns:** `(Anonymous function)`

___
<a id="modelarray"></a>

###  modelArray

▸ **modelArray**<T,R>(data: *`Array`<`any`>*, entityConstructor: *[DataEntityConstructor](interfaces/dataentityconstructor.md)<`T`>*, paris: *[Paris](classes/paris.md)*, dataOptions?: *[DataOptions](interfaces/dataoptions.md)*, query?: *[DataQuery](interfaces/dataquery.md)*): `Observable`<`Array`<`T`>>

*Defined in [repository/data-to-model.ts:35](https://github.com/Microsoft/paris/blob/d161fde/lib/repository/data-to-model.ts#L35)*

**Type parameters:**

#### T :  [ModelBase](classes/modelbase.md)
#### R 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| data | `Array`<`any`> | - |
| entityConstructor | [DataEntityConstructor](interfaces/dataentityconstructor.md)<`T`> | - |
| paris | [Paris](classes/paris.md) | - |
| `Default value` dataOptions | [DataOptions](interfaces/dataoptions.md) |  defaultDataOptions |
| `Optional` query | [DataQuery](interfaces/dataquery.md) | - |

**Returns:** `Observable`<`Array`<`T`>>

___
<a id="modelitem"></a>

###  modelItem

▸ **modelItem**<T,R>(entityConstructor: *[DataEntityConstructor](interfaces/dataentityconstructor.md)<`T`>*, data: *`R`*, paris: *[Paris](classes/paris.md)*, dataOptions?: *[DataOptions](interfaces/dataoptions.md)*, query?: *[DataQuery](interfaces/dataquery.md)*): `Observable`<`T`>

*Defined in [repository/data-to-model.ts:51](https://github.com/Microsoft/paris/blob/d161fde/lib/repository/data-to-model.ts#L51)*

**Type parameters:**

#### T :  [ModelBase](classes/modelbase.md)
#### R 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](interfaces/dataentityconstructor.md)<`T`> | - |
| data | `R` | - |
| paris | [Paris](classes/paris.md) | - |
| `Default value` dataOptions | [DataOptions](interfaces/dataoptions.md) |  defaultDataOptions |
| `Optional` query | [DataQuery](interfaces/dataquery.md) | - |

**Returns:** `Observable`<`T`>

___
<a id="querytohttpoptions"></a>

###  queryToHttpOptions

▸ **queryToHttpOptions**(query?: *[DataQuery](interfaces/dataquery.md)*): [HttpOptions](interfaces/httpoptions.md)

*Defined in [dataset/query-to-http.ts:5](https://github.com/Microsoft/paris/blob/d161fde/lib/dataset/query-to-http.ts#L5)*

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](interfaces/dataquery.md) |

**Returns:** [HttpOptions](interfaces/httpoptions.md)

___
<a id="rawdatatodataset"></a>

###  rawDataToDataSet

▸ **rawDataToDataSet**<T,R>(rawDataSet: *`any`*, entityConstructor: *[DataEntityConstructor](interfaces/dataentityconstructor.md)<`T`>*, allItemsProperty: *`string`*, paris: *[Paris](classes/paris.md)*, dataOptions?: *[DataOptions](interfaces/dataoptions.md)*, query?: *[DataQuery](interfaces/dataquery.md)*): `Observable`<[DataSet](interfaces/dataset.md)<`T`>>

*Defined in [repository/data-to-model.ts:11](https://github.com/Microsoft/paris/blob/d161fde/lib/repository/data-to-model.ts#L11)*

**Type parameters:**

#### T :  [ModelBase](classes/modelbase.md)
#### R 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| rawDataSet | `any` | - |
| entityConstructor | [DataEntityConstructor](interfaces/dataentityconstructor.md)<`T`> | - |
| allItemsProperty | `string` | - |
| paris | [Paris](classes/paris.md) | - |
| `Default value` dataOptions | [DataOptions](interfaces/dataoptions.md) |  defaultDataOptions |
| `Optional` query | [DataQuery](interfaces/dataquery.md) | - |

**Returns:** `Observable`<[DataSet](interfaces/dataset.md)<`T`>>

___

## Object literals

<a id="defaultconfig"></a>

### `<Const>` defaultConfig

**defaultConfig**: *`object`*

*Defined in [config/paris-config.ts:11](https://github.com/Microsoft/paris/blob/d161fde/lib/config/paris-config.ts#L11)*

<a id="defaultconfig.allitemsproperty"></a>

####  allItemsProperty

**● allItemsProperty**: *`string`* = "items"

*Defined in [config/paris-config.ts:12](https://github.com/Microsoft/paris/blob/d161fde/lib/config/paris-config.ts#L12)*

___
<a id="defaultconfig.entityidproperty"></a>

####  entityIdProperty

**● entityIdProperty**: *`string`* = "id"

*Defined in [config/paris-config.ts:13](https://github.com/Microsoft/paris/blob/d161fde/lib/config/paris-config.ts#L13)*

___

___
<a id="defaultdataoptions"></a>

### `<Const>` defaultDataOptions

**defaultDataOptions**: *`object`*

*Defined in [dataset/data.options.ts:18](https://github.com/Microsoft/paris/blob/d161fde/lib/dataset/data.options.ts#L18)*

<a id="defaultdataoptions.allowcache"></a>

####  allowCache

**● allowCache**: *`true`* = true

*Defined in [dataset/data.options.ts:19](https://github.com/Microsoft/paris/blob/d161fde/lib/dataset/data.options.ts#L19)*

___
<a id="defaultdataoptions.availability"></a>

####  availability

**● availability**: *[deep](enums/dataavailability.md#deep)* =  DataAvailability.deep

*Defined in [dataset/data.options.ts:20](https://github.com/Microsoft/paris/blob/d161fde/lib/dataset/data.options.ts#L20)*

___

___

