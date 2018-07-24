[wcdportal.paris](../README.md) > ["entity/entity-field"](../modules/_entity_entity_field_.md) > [Field](../interfaces/_entity_entity_field_.field.md)

# Interface: Field

## Hierarchy

 [FieldConfig](_entity_entity_field_config_.fieldconfig.md)

**↳ Field**

## Index

### Properties

* [arrayOf](_entity_entity_field_.field.md#arrayof)
* [data](_entity_entity_field_.field.md#data)
* [defaultValue](_entity_entity_field_.field.md#defaultvalue)
* [entity](_entity_entity_field_.field.md#entity)
* [id](_entity_entity_field_.field.md#id)
* [isArray](_entity_entity_field_.field.md#isarray)
* [name](_entity_entity_field_.field.md#name)
* [parse](_entity_entity_field_.field.md#parse)
* [require](_entity_entity_field_.field.md#require)
* [required](_entity_entity_field_.field.md#required)
* [serialize](_entity_entity_field_.field.md#serialize)
* [type](_entity_entity_field_.field.md#type)

---

## Properties

<a id="arrayof"></a>

### `<Optional>` arrayOf

**● arrayOf**: *[DataEntityType](_entity_data_entity_base_.dataentitytype.md)*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[arrayOf](_entity_entity_field_config_.fieldconfig.md#arrayof)*

*Defined in [entity/entity-field.config.ts:88](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L88)*

`arrayOf` is required when the property's type is an array of a sub-model type. It's required because the ES6 Reflect-metadata module that Paris uses to infer the types of properties doesn't support generics.
*__example__*: Using a model field's arrayOf configuration for assigning an array sub-model // Without the arrayOf, addresses won't be modeled by Paris.

*__entityfield({__*: arrayOf: Address }) addresses: Array

___
<a id="data"></a>

### `<Optional>` data

**● data**: * "__self" &#124; `string` &#124; `Array`<`string`>
*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[data](_entity_entity_field_config_.fieldconfig.md#data)*

*Defined in [entity/entity-field.config.ts:72](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L72)*

Specifies which property in the raw data should be assigned to the model's property. By default, Paris looks for a property of the same name as the property in the model. i.e:

If an entity has the following property definition:
*__entityfield()__*: name:string;

Then when creating the model, if the raw data contains a `name` property with value 'Anna', the resulting model will have a `name` property with value 'Anna'.

*__example__*: Mapping from a different raw data property with `data` If your raw data has properties in snake-case rather than camel-case, you'd need to map the properties:

*__entityfield({__*: data: "creation_date" }) creationData: Date;

*__example__*: Using the first available value from the raw data for the model's property If an array of strings is provided for `data`, Paris will assign to the model's property value the first value from the raw data which isn't undefined or null:

*__entityfield({__*: data: \['creation\_date', 'init\_date', 'start_date'\] }) date: Date;

If the raw data is: { "creation\_date": null, "start\_date": 1532422166428 }

Then the model's `date` property will have a value of Date(1532422166428), since both creation\_date and init\_date have no value in the data.

*__example__*: Using '**self' for data to pass the whole raw data In the case when we want to separate some properties of the raw data to a sub-model, it's possible to use the special value '**self' for the `data` field configuration. This passes the whole raw data object to the field's creation, rather than just the value of a property. e.g:

Person extends EntityModelBase{ @EntityField() name:string;

```
@EntityField({ data: '__self' })
    address:Address;
```

}

In case we want to separate all address properties from a user into an encapsulated object, for the following raw data:

{ "name": "Anna", "street": "Prinsengracht 263-267", "zip": "1016 GV", "city": "Amsterdam", "country": "Holland" }

___
<a id="defaultvalue"></a>

### `<Optional>` defaultValue

**● defaultValue**: *`any`*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[defaultValue](_entity_entity_field_config_.fieldconfig.md#defaultvalue)*

*Defined in [entity/entity-field.config.ts:77](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L77)*

A value to assign to the property if the raw data is `null` or undefined.

___
<a id="entity"></a>

### `<Optional>` entity

**● entity**: *[DataEntityType](_entity_data_entity_base_.dataentitytype.md)*

*Defined in [entity/entity-field.ts:5](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.ts#L5)*

___
<a id="id"></a>

### `<Optional>` id

**● id**: *`string`*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[id](_entity_entity_field_config_.fieldconfig.md#id)*

*Defined in [entity/entity-field.config.ts:12](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L12)*

An ID for the field. By default, the ID is the property's name.

___
<a id="isarray"></a>

### `<Optional>` isArray

**● isArray**: *`boolean`*

*Defined in [entity/entity-field.ts:7](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.ts#L7)*

___
<a id="name"></a>

### `<Optional>` name

**● name**: *`string`*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[name](_entity_entity_field_config_.fieldconfig.md#name)*

*Defined in [entity/entity-field.config.ts:17](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L17)*

Optional name to assign to the field. May be used for reflection, debugging, etc.

___
<a id="parse"></a>

### `<Optional>` parse

**● parse**: *`function`*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[parse](_entity_entity_field_config_.fieldconfig.md#parse)*

*Defined in [entity/entity-field.config.ts:131](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L131)*

Parses the raw data before it's used by Paris to create the property's value Sometimes the value in the raw data is not formatted as we'd like, or more information might be needed to create the desired value. A field's `parse` configuration is available for changing the raw data before it's passed to Paris. Important: `parse` should return a new RAW data, not a Paris model.
*__example__*: Parsing a bitwise value into an array

*__entityfield({__*: ```
arrayOf: NotificationFormat,
    parse: (formatBitWise: number) => {
        return notificationFormatValues.reduce((formats: Array<number>, notificationFormat) => {
            return notificationFormat.id > 0 && (formatBitWise & notificationFormat.id) ? [...formats, notificationFormat.id] : formats;
        }, []);
    },
})
```

formatFlavor: Array;

*__param__*: The field's data from the raw data

*__param__*: The whole object's raw data

*__param__*: The query (if any) that was used for getting the data

*__returns__*: new raw data.

#### Type declaration
▸(fieldData?: *`any`*, itemData?: *`any`*, query?: *[DataQuery](_dataset_data_query_.dataquery.md)*): `any`

**Parameters:**

| Param | Type |
| ------ | ------ |
| `Optional` fieldData | `any` |
| `Optional` itemData | `any` |
| `Optional` query | [DataQuery](_dataset_data_query_.dataquery.md) |

**Returns:** `any`

___
<a id="require"></a>

### `<Optional>` require

**● require**: * `function` &#124; `string`
*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[require](_entity_entity_field_config_.fieldconfig.md#require)*

*Defined in [entity/entity-field.config.ts:108](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L108)*

A condition that has to be satisfied in order to assign value to the property.
*__example__*: Assigning ZIP code only if street exists

*__entityfield({__*: require: "street" }) zip:string;

*__example__*: Assigning ZIP code only if both street and country exist

*__entityfield({__*: require: (data:AddressRawData) => data.street && data.country }) zip:string;

___
<a id="required"></a>

### `<Optional>` required

**● required**: *`boolean`*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[required](_entity_entity_field_config_.fieldconfig.md#required)*

*Defined in [entity/entity-field.config.ts:95](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L95)*

If a field's `required` is set to `true`, it means that the property must have a value for the whole model to be created. If `required` is `true` and the property has a value of `null` or `undefined`, then the model itself will be null.
*__default__*: false

___
<a id="serialize"></a>

### `<Optional>` serialize

**● serialize**: * `false` &#124; `function`
*

*Inherited from [FieldConfig](_entity_entity_field_config_.fieldconfig.md).[serialize](_entity_entity_field_config_.fieldconfig.md#serialize)*

*Defined in [entity/entity-field.config.ts:137](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.config.ts#L137)*

A method used to serialize the model field's data back into raw data, to be used when saving the model to backend. `serialize` may also be set to `false`, in which case the field won't be included in the serialized model.

___
<a id="type"></a>

### `<Optional>` type

**● type**: *`Function`*

*Defined in [entity/entity-field.ts:6](https://github.com/Microsoft/paris/blob/953918e/lib/entity/entity-field.ts#L6)*

___

