[wcdportal.paris](../README.md) > [IRelationshipRepository](../interfaces/irelationshiprepository.md)

# Interface: IRelationshipRepository

## Type parameters
#### TSource :  [ModelBase](../classes/modelbase.md)
#### TResult :  [ModelBase](../classes/modelbase.md)
## Hierarchy

 [IReadonlyRepository](ireadonlyrepository.md)<`TResult`>

**↳ IRelationshipRepository**

## Implemented by

* [RelationshipRepository](../classes/relationshiprepository.md)

## Index

### Properties

* [allItems$](irelationshiprepository.md#allitems_)
* [allowedTypes](irelationshiprepository.md#allowedtypes)
* [createItem](irelationshiprepository.md#createitem)
* [createNewItem](irelationshiprepository.md#createnewitem)
* [dataEntityType](irelationshiprepository.md#dataentitytype)
* [endpointName](irelationshiprepository.md#endpointname)
* [entity](irelationshiprepository.md#entity)
* [getEndpointUrl](irelationshiprepository.md#getendpointurl)
* [getItemById](irelationshiprepository.md#getitembyid)
* [getRelatedItem](irelationshiprepository.md#getrelateditem)
* [query](irelationshiprepository.md#query)
* [queryForItem](irelationshiprepository.md#queryforitem)
* [relationshipConfig](irelationshiprepository.md#relationshipconfig)
* [serializeItem](irelationshiprepository.md#serializeitem)
* [sourceEntityType](irelationshiprepository.md#sourceentitytype)

---

## Properties

<a id="allitems_"></a>

###  allItems$

**● allItems$**: *`Observable`<`Array`<`TResult`>>*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[allItems$](ireadonlyrepository.md#allitems_)*

*Defined in [repository/repository.interface.ts:15](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L15)*

___
<a id="allowedtypes"></a>

###  allowedTypes

**● allowedTypes**: *`Set`<[RelationshipType](../enums/relationshiptype.md)>*

*Defined in [repository/relationship-repository.ts:173](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L173)*

___
<a id="createitem"></a>

###  createItem

**● createItem**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[createItem](ireadonlyrepository.md#createitem)*

*Defined in [repository/repository.interface.ts:10](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L10)*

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

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[createNewItem](ireadonlyrepository.md#createnewitem)*

*Defined in [repository/repository.interface.ts:11](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L11)*

#### Type declaration
▸(): `TResult`

**Returns:** `TResult`

___
<a id="dataentitytype"></a>

###  dataEntityType

**● dataEntityType**: *[DataEntityType](dataentitytype.md)*

*Defined in [repository/relationship-repository.ts:169](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L169)*

___
<a id="endpointname"></a>

###  endpointName

**● endpointName**: *`string`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[endpointName](ireadonlyrepository.md#endpointname)*

*Defined in [repository/repository.interface.ts:16](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L16)*

___
<a id="entity"></a>

###  entity

**● entity**: *[IEntityConfigBase](ientityconfigbase.md)*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[entity](ireadonlyrepository.md#entity)*

*Defined in [repository/repository.interface.ts:9](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L9)*

___
<a id="getendpointurl"></a>

###  getEndpointUrl

**● getEndpointUrl**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[getEndpointUrl](ireadonlyrepository.md#getendpointurl)*

*Defined in [repository/repository.interface.ts:17](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L17)*

#### Type declaration
▸(query?: *[DataQuery](dataquery.md)*): `string`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` query | [DataQuery](dataquery.md) |

**Returns:** `string`

___
<a id="getitembyid"></a>

###  getItemById

**● getItemById**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[getItemById](ireadonlyrepository.md#getitembyid)*

*Defined in [repository/repository.interface.ts:12](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L12)*

#### Type declaration
▸(id: *`any`*, options?: *[DataOptions](dataoptions.md)*, params?: *`object`*): `Observable`<`TResult`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| id | `any` |
| `Optional` options | [DataOptions](dataoptions.md) |
| `Optional` params | `object` |

**Returns:** `Observable`<`TResult`>

___
<a id="getrelateditem"></a>

###  getRelatedItem

**● getRelatedItem**: *`function`*

*Defined in [repository/relationship-repository.ts:172](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L172)*

#### Type declaration
▸(itemId?: *`any`*, query?: *[DataQuery](dataquery.md)*, dataOptions?: *[DataOptions](dataoptions.md)*): `Observable`<`TResult`>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` itemId | `any` |
| `Optional` query | [DataQuery](dataquery.md) |
| `Optional` dataOptions | [DataOptions](dataoptions.md) |

**Returns:** `Observable`<`TResult`>

___
<a id="query"></a>

###  query

**● query**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[query](ireadonlyrepository.md#query)*

*Defined in [repository/repository.interface.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L13)*

#### Type declaration
▸(options?: *[DataQuery](dataquery.md)*): `Observable`<[DataSet](dataset.md)<`TResult`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` options | [DataQuery](dataquery.md) |

**Returns:** `Observable`<[DataSet](dataset.md)<`TResult`>>

___
<a id="queryforitem"></a>

###  queryForItem

**● queryForItem**: *`function`*

*Defined in [repository/relationship-repository.ts:171](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L171)*

#### Type declaration
▸(sourceItem: *`TSource`*, query?: *[DataQuery](dataquery.md)*, dataOptions?: *[DataOptions](dataoptions.md)*): `Observable`<[DataSet](dataset.md)<`TResult`>>

**Parameters:**

| Param | Type |
| ------ | ------ |
| sourceItem | `TSource` |
| `Optional` query | [DataQuery](dataquery.md) |
| `Optional` dataOptions | [DataOptions](dataoptions.md) |

**Returns:** `Observable`<[DataSet](dataset.md)<`TResult`>>

___
<a id="relationshipconfig"></a>

###  relationshipConfig

**● relationshipConfig**: *[EntityRelationshipConfig](entityrelationshipconfig.md)*

*Defined in [repository/relationship-repository.ts:170](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L170)*

___
<a id="serializeitem"></a>

###  serializeItem

**● serializeItem**: *`function`*

*Inherited from [IReadonlyRepository](ireadonlyrepository.md).[serializeItem](ireadonlyrepository.md#serializeitem)*

*Defined in [repository/repository.interface.ts:14](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/repository.interface.ts#L14)*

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

**● sourceEntityType**: *[DataEntityType](dataentitytype.md)*

*Defined in [repository/relationship-repository.ts:168](https://github.com/Microsoft/paris/blob/cc829d5/lib/repository/relationship-repository.ts#L168)*

___

