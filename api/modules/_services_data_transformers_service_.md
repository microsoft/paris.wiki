[wcdportal.paris](../README.md) > ["services/data-transformers.service"](../modules/_services_data_transformers_service_.md)

# External module: "services/data-transformers.service"

## Index

### Classes

* [DataTransformersService](../classes/_services_data_transformers_service_.datatransformersservice.md)

### Interfaces

* [DataTransformer](../interfaces/_services_data_transformers_service_.datatransformer.md)

### Variables

* [transformers](_services_data_transformers_service_.md#transformers)
* [transformersMap](_services_data_transformers_service_.md#transformersmap)

---

## Variables

<a id="transformers"></a>

### `<Const>` transformers

**● transformers**: *`Array`<[DataTransformer](../interfaces/_services_data_transformers_service_.datatransformer.md)>* =  [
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

*Defined in [services/data-transformers.service.ts:1](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-transformers.service.ts#L1)*

___
<a id="transformersmap"></a>

### `<Const>` transformersMap

**● transformersMap**: *`Map`<`Function`, [DataTransformer](../interfaces/_services_data_transformers_service_.datatransformer.md)>* =  new Map

*Defined in [services/data-transformers.service.ts:14](https://github.com/Microsoft/paris/blob/953918e/lib/services/data-transformers.service.ts#L14)*

___

