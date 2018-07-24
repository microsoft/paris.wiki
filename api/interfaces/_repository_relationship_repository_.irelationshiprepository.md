[wcdportal.paris](../README.md) > ["repository/relationship-repository"](../modules/_repository_relationship_repository_.md) > [IRelationshipRepository](../interfaces/_repository_relationship_repository_.irelationshiprepository.md)

# Interface: IRelationshipRepository

## Type parameters
#### TSource :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### TResult :  [ModelBase](../classes/_models_model_base_.modelbase.md)
## Hierarchy

 [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md)<`TResult`>

**↳ IRelationshipRepository**

## Implemented by

* [RelationshipRepository](../classes/_repository_relationship_repository_.relationshiprepository.md)

## Index

### Properties

* [allItems$](_repository_relationship_repository_.irelationshiprepository.md#allitems_)
* [allowedTypes](_repository_relationship_repository_.irelationshiprepository.md#allowedtypes)
* [createItem](_repository_relationship_repository_.irelationshiprepository.md#createitem)
* [createNewItem](_repository_relationship_repository_.irelationshiprepository.md#createnewitem)
* [dataEntityType](_repository_relationship_repository_.irelationshiprepository.md#dataentitytype)
* [endpointName](_repository_relationship_repository_.irelationshiprepository.md#endpointname)
* [entity](_repository_relationship_repository_.irelationshiprepository.md#entity)
* [getEndpointUrl](_repository_relationship_repository_.irelationshiprepository.md#getendpointurl)
* [getItemById](_repository_relationship_repository_.irelationshiprepository.md#getitembyid)
* [getRelatedItem](_repository_relationship_repository_.irelationshiprepository.md#getrelateditem)
* [query](_repository_relationship_repository_.irelationshiprepository.md#query)
* [queryForItem](_repository_relationship_repository_.irelationshiprepository.md#queryforitem)
* [relationshipConfig](_repository_relationship_repository_.irelationshiprepository.md#relationshipconfig)
* [serializeItem](_repository_relationship_repository_.irelationshiprepository.md#serializeitem)
* [sourceEntityType](_repository_relationship_repository_.irelationshiprepository.md#sourceentitytype)

---

## Properties

<a id="allitems_"></a>

###  allItems$

**● allItems$**: *`Observable`<`Array`<`TResult`>>*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[allItems$](_repository_repository_interface_.ireadonlyrepository.md#allitems_)*

*Defined in [repository/repository.interface.ts:15](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L15)*

___
<a id="allowedtypes"></a>

###  allowedTypes

**● allowedTypes**: *`Set`<[RelationshipType](../enums/_models_relationship_type_enum_.relationshiptype.md)>*

*Defined in [repository/relationship-repository.ts:173](https://github.com/Microsoft/paris/blob/953918e/lib/repository/relationship-repository.ts#L173)*

___
<a id="createitem"></a>

###  createItem

**● createItem**: *`function`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[createItem](_repository_repository_interface_.ireadonlyrepository.md#createitem)*

*Defined in [repository/repository.interface.ts:10](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L10)*

#### Type declaration
▸(itemData: *`any`*): `Observable`<`Readonly`<`TResult`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| itemData | `any` |

**Returns:** `Observable`<`Readonly`<`TResult`>>

___
<a id="createnewitem"></a>

###  createNewItem

**● createNewItem**: *`function`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[createNewItem](_repository_repository_interface_.ireadonlyrepository.md#createnewitem)*

*Defined in [repository/repository.interface.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L11)*

#### Type declaration
▸(): `TResult`

**Returns:** `TResult`

___
<a id="dataentitytype"></a>

###  dataEntityType

**● dataEntityType**: *[DataEntityType](_entity_data_entity_base_.dataentitytype.md)*

*Defined in [repository/relationship-repository.ts:169](https://github.com/Microsoft/paris/blob/953918e/lib/repository/relationship-repository.ts#L169)*

___
<a id="endpointname"></a>

###  endpointName

**● endpointName**: *`string`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[endpointName](_repository_repository_interface_.ireadonlyrepository.md#endpointname)*

*Defined in [repository/repository.interface.ts:16](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L16)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](_entity_entity_config_base_.ientityconfigbase.md)*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[entity](_repository_repository_interface_.ireadonlyrepository.md#entity)*

*Defined in [repository/repository.interface.ts:9](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L9)*

___
<a id="getendpointurl"></a>

###  getEndpointUrl

**● getEndpointUrl**: *`function`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[getEndpointUrl](_repository_repository_interface_.ireadonlyrepository.md#getendpointurl)*

*Defined in [repository/repository.interface.ts:17](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L17)*

#### Type declaration
▸(query?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

**● getItemById**: *`function`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[getItemById](_repository_repository_interface_.ireadonlyrepository.md#getitembyid)*

*Defined in [repository/repository.interface.ts:12](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L12)*

#### Type declaration
▸(id: *`any`*, options?: *[DataOptions](_dataset_data_options_.dataoptions.md)*, params?: *`object`*): `Observable`<`TResult`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| id | `any` |
| `Optional` options | [DataOptions](_dataset_data_options_.dataoptions.md) |
| `Optional` params | `object` |

**Returns:** `Observable`<`TResult`>

___
<a id="getrelateditem"></a>

###  getRelatedItem

**● getRelatedItem**: *`function`*

*Defined in [repository/relationship-repository.ts:172](https://github.com/Microsoft/paris/blob/953918e/lib/repository/relationship-repository.ts#L172)*

#### Type declaration
▸(itemId?: *`any`*, query?: *[DataQuery](_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](_dataset_data_options_.dataoptions.md)*): `Observable`<`TResult`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` itemId | `any` |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |
| `Optional` dataOptions | [DataOptions](_dataset_data_options_.dataoptions.md) |

**Returns:** `Observable`<`TResult`>

___
<a id="query"></a>

###  query

**● query**: *`function`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[query](_repository_repository_interface_.ireadonlyrepository.md#query)*

*Defined in [repository/repository.interface.ts:13](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L13)*

#### Type declaration
▸(options?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `Observable`<[DataSet](_dataset_dataset_.dataset.md)<`TResult`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` options | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `Observable`<[DataSet](_dataset_dataset_.dataset.md)<`TResult`>>

___
<a id="queryforitem"></a>

###  queryForItem

**● queryForItem**: *`function`*

*Defined in [repository/relationship-repository.ts:171](https://github.com/Microsoft/paris/blob/953918e/lib/repository/relationship-repository.ts#L171)*

#### Type declaration
▸(sourceItem: *`TSource`*, query?: *[DataQuery](_dataset_data_query_.dataquery.md)*, dataOptions?: *[DataOptions](_dataset_data_options_.dataoptions.md)*): `Observable`<[DataSet](_dataset_dataset_.dataset.md)<`TResult`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| sourceItem | `TSource` |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |
| `Optional` dataOptions | [DataOptions](_dataset_data_options_.dataoptions.md) |

**Returns:** `Observable`<[DataSet](_dataset_dataset_.dataset.md)<`TResult`>>

___
<a id="relationshipconfig"></a>

###  relationshipConfig

**● relationshipConfig**: *[EntityRelationshipConfig](_entity_entity_relationship_.entityrelationshipconfig.md)*

*Defined in [repository/relationship-repository.ts:170](https://github.com/Microsoft/paris/blob/953918e/lib/repository/relationship-repository.ts#L170)*

___
<a id="serializeitem"></a>

###  serializeItem

**● serializeItem**: *`function`*

*Inherited from [IReadonlyRepository](_repository_repository_interface_.ireadonlyrepository.md).[serializeItem](_repository_repository_interface_.ireadonlyrepository.md#serializeitem)*

*Defined in [repository/repository.interface.ts:14](https://github.com/Microsoft/paris/blob/953918e/lib/repository/repository.interface.ts#L14)*

#### Type declaration
▸(item: *`TResult`*, serializationData?: *`any`*): `Object`

**Parameters:**

| Param | Type |
| ------ | ------ |
| item | `TResult` |
| `Optional` serializationData | `any` |

**Returns:** `Object`

___
<a id="sourceentitytype"></a>

###  sourceEntityType

**● sourceEntityType**: *[DataEntityType](_entity_data_entity_base_.dataentitytype.md)*

*Defined in [repository/relationship-repository.ts:168](https://github.com/Microsoft/paris/blob/953918e/lib/repository/relationship-repository.ts#L168)*

___

