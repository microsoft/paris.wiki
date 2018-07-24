[wcdportal.paris](../README.md) > [DataAvailability](../enums/dataavailability.md)

# Enumeration: DataAvailability

The modes for creating sub-models in a model.

## Index

### Enumeration members

* [available](dataavailability.md#available)
* [deep](dataavailability.md#deep)
* [flat](dataavailability.md#flat)

---

## Enumeration members

<a id="available"></a>

###  available

**available**: 

*Defined in [dataset/data-availability.enum.ts:18](https://github.com/Microsoft/paris/blob/cc829d5/lib/dataset/data-availability.enum.ts#L18)*

Only sub-models that are cached will be created. Data for sub-models won't be fetched from backend.

___
<a id="deep"></a>

###  deep

**deep**: 

*Defined in [dataset/data-availability.enum.ts:8](https://github.com/Microsoft/paris/blob/cc829d5/lib/dataset/data-availability.enum.ts#L8)*

All sub-models are created. Those that are not cached in Repositories will be fetched from backend.

___
<a id="flat"></a>

###  flat

**flat**: 

*Defined in [dataset/data-availability.enum.ts:13](https://github.com/Microsoft/paris/blob/cc829d5/lib/dataset/data-availability.enum.ts#L13)*

Only sub-models of the requested model are fetched. Sub-models of sub-models won't be fetched from backend.

___

