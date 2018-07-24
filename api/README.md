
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

### External modules

* ["config/paris-config"](modules/_config_paris_config_.md)
* ["dataset/data-availability.enum"](modules/_dataset_data_availability_enum_.md)
* ["dataset/data-query"](modules/_dataset_data_query_.md)
* ["dataset/data-query-sort"](modules/_dataset_data_query_sort_.md)
* ["dataset/data.options"](modules/_dataset_data_options_.md)
* ["dataset/dataset"](modules/_dataset_dataset_.md)
* ["dataset/query-to-http"](modules/_dataset_query_to_http_.md)
* ["entity/api-call.decorator"](modules/_entity_api_call_decorator_.md)
* ["entity/data-entity.base"](modules/_entity_data_entity_base_.md)
* ["entity/entity-config.base"](modules/_entity_entity_config_base_.md)
* ["entity/entity-field"](modules/_entity_entity_field_.md)
* ["entity/entity-field.config"](modules/_entity_entity_field_config_.md)
* ["entity/entity-field.decorator"](modules/_entity_entity_field_decorator_.md)
* ["entity/entity-fields"](modules/_entity_entity_fields_.md)
* ["entity/entity-relationship"](modules/_entity_entity_relationship_.md)
* ["entity/entity-relationship-repository-type"](modules/_entity_entity_relationship_repository_type_.md)
* ["entity/entity-relationship.decorator"](modules/_entity_entity_relationship_decorator_.md)
* ["entity/entity.config"](modules/_entity_entity_config_.md)
* ["entity/entity.decorator"](modules/_entity_entity_decorator_.md)
* ["entity/value-object.decorator"](modules/_entity_value_object_decorator_.md)
* ["events/entity-error.event"](modules/_events_entity_error_event_.md)
* ["events/entity.event"](modules/_events_entity_event_.md)
* ["events/remove-entities.event"](modules/_events_remove_entities_event_.md)
* ["events/save-entity.event"](modules/_events_save_entity_event_.md)
* ["main"](modules/_main_.md)
* ["mock/todo.entity"](modules/_mock_todo_entity_.md)
* ["models/api-call-backend-config.interface"](modules/_models_api_call_backend_config_interface_.md)
* ["models/api-call.model"](modules/_models_api_call_model_.md)
* ["models/entity-config-base.interface"](modules/_models_entity_config_base_interface_.md)
* ["models/entity-id.type"](modules/_models_entity_id_type_.md)
* ["models/entity-model.base"](modules/_models_entity_model_base_.md)
* ["models/index"](modules/_models_index_.md)
* ["models/model.base"](modules/_models_model_base_.md)
* ["models/relationship-type.enum"](modules/_models_relationship_type_enum_.md)
* ["repository/data-to-model"](modules/_repository_data_to_model_.md)
* ["repository/readonly-repository"](modules/_repository_readonly_repository_.md)
* ["repository/relationship-repository"](modules/_repository_relationship_repository_.md)
* ["repository/repository"](modules/_repository_repository_.md)
* ["repository/repository.interface"](modules/_repository_repository_interface_.md)
* ["services/cache"](modules/_services_cache_.md)
* ["services/data-store.service"](modules/_services_data_store_service_.md)
* ["services/data-transformers.service"](modules/_services_data_transformers_service_.md)
* ["services/entities.service"](modules/_services_entities_service_.md)
* ["services/entities.service.base"](modules/_services_entities_service_base_.md)
* ["services/entity-fields.service"](modules/_services_entity_fields_service_.md)
* ["services/entity-relationships.service"](modules/_services_entity_relationships_service_.md)
* ["services/errors.service"](modules/_services_errors_service_.md)
* ["services/http.service"](modules/_services_http_service_.md)
* ["services/immutability"](modules/_services_immutability_.md)
* ["services/paris"](modules/_services_paris_.md)
* ["services/paris.init.spec"](modules/_services_paris_init_spec_.md)
* ["services/paris.spec"](modules/_services_paris_spec_.md)
* ["services/value-objects.service"](modules/_services_value_objects_service_.md)

---

