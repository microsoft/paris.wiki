[wcdportal.paris](../README.md) > ["repository/data-to-model"](../modules/_repository_data_to_model_.md)

# External module: "repository/data-to-model"

## Index

### Functions

* [modelArray](_repository_data_to_model_.md#modelarray)
* [modelItem](_repository_data_to_model_.md#modelitem)
* [rawDataToDataSet](_repository_data_to_model_.md#rawdatatodataset)

---

## Functions

<a id="modelarray"></a>

###  modelArray

▸ **modelArray**T,R(data: *`Array`<`any`>*, entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, paris: *[Paris](../classes/_services_paris_.paris.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`Array`<`T`>>

*Defined in [repository/data-to-model.ts:35](https://github.com/Microsoft/paris/blob/953918e/lib/repository/data-to-model.ts#L35)*

**Type parameters:**

#### T :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### R 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| data | `Array`<`any`> | - |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> | - |
| paris | [Paris](../classes/_services_paris_.paris.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |

**Returns:** `Observable`<`Array`<`T`>>

___
<a id="modelitem"></a>

###  modelItem

▸ **modelItem**T,R(entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, data: *`R`*, paris: *[Paris](../classes/_services_paris_.paris.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<`T`>

*Defined in [repository/data-to-model.ts:51](https://github.com/Microsoft/paris/blob/953918e/lib/repository/data-to-model.ts#L51)*

**Type parameters:**

#### T :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### R 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> | - |
| data | `R` | - |
| paris | [Paris](../classes/_services_paris_.paris.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |

**Returns:** `Observable`<`T`>

___
<a id="rawdatatodataset"></a>

###  rawDataToDataSet

▸ **rawDataToDataSet**T,R(rawDataSet: *`any`*, entityConstructor: *[DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`>*, allItemsProperty: *`string`*, paris: *[Paris](../classes/_services_paris_.paris.md)*, dataOptions?: *[DataOptions](../interfaces/_dataset_data_options_.dataoptions.md)*, query?: *[DataQuery](../interfaces/_dataset_data_query_.dataquery.md)*): `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

*Defined in [repository/data-to-model.ts:11](https://github.com/Microsoft/paris/blob/953918e/lib/repository/data-to-model.ts#L11)*

**Type parameters:**

#### T :  [ModelBase](../classes/_models_model_base_.modelbase.md)
#### R 
**Parameters:**

| Param | Type | Default value |
| ------ | ------ | ------ |
| rawDataSet | `any` | - |
| entityConstructor | [DataEntityConstructor](../interfaces/_entity_data_entity_base_.dataentityconstructor.md)<`T`> | - |
| allItemsProperty | `string` | - |
| paris | [Paris](../classes/_services_paris_.paris.md) | - |
| `Default value` dataOptions | [DataOptions](../interfaces/_dataset_data_options_.dataoptions.md) |  defaultDataOptions |
| `Optional` query | [DataQuery](../interfaces/_dataset_data_query_.dataquery.md) | - |

**Returns:** `Observable`<[DataSet](../interfaces/_dataset_dataset_.dataset.md)<`T`>>

___

