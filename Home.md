<!-- TOC -->

-	[Overview](#overview)
-	[API Abstraction](#api-abstraction)
-	[API standardization](#api-standardization)
-   [Models](#models)
-   [Aggregate roots](#aggregate-roots)

<!-- /TOC -->

## Overview

Large, multi-team projects, require a high level of collaboration and standardization, without which development can be significantly slowed down.

Paris implements the [Domain Driven Design](https://en.wikipedia.org/wiki/Domain-driven_design) methodology, which focuses on common language and your product's data definition as the center of development. By defining the entities in your domain and how to access them through APIs, Paris allows teams to essentially auto-generate a strongly-typed TypeScript SDK of your product's data.


## API Abstraction

To interact with the backend, the front-end requires prior knowledge of the APIs provided by the backend.
For example, in order to retrieve all the todo items in a To Do app, the developer of the front-end would have to know that the API to call is /api/todo. For marking a todo item as 'Done', the API could be POST /api/todo/{ID}/close or it could be PUT /api/todo/{ID} with the new status, or it could be PATCH /api/todo/{ID} with only the new status.

In the front-end code, we usually create a service layer that mirrors the backend API, so the API can be defined once in the front-end and thereafter developers can use that service instead of fetching data directly through HTTP. Paris provides an easy way to define these services, which it calls 'Repositories', by just defining the data models and API endpoints involved.

*Example:*

First, we define an entity:

```typescript
@Entity({
    singularName: "Todo item",
    pluralName: "Todo items",
    endpoint: "todo"
})
export class TodoItem extends EntityModelBase<number>{
    @EntityField()
    text:string;

    @EntityField()
    date:Date;

    @EntityField()
    status:TodoItemStatus;
}
```

This does the following:

1. Defines a TypeScript class that represents our app's TodoItem
2. Defines the API from which data is retrieved from backend for todo items (`endpoint: "todo"`)
3. Registers the TodoItem class as a Paris Entity (the @Entity decorator does this).

Now that we have a Paris Entity, we can use Paris for fetching data and getting it as strong-typed objects:

```typescript
const paris = new Paris({ apiRoot: '/api' });

// HTTP call: GET /api/todo
paris.query(TodoItem)
    .subscribe((todoItems:DataSet<TodoItem>) => console.log('Current items: ', todoItems.items));

// HTTP call GET /api/todo/1
paris.getItemById(TodoItem, 1)
    .subscribe((todoItem:TodoItem) => console.log('Todo item with ID === 1: ', todoItem));
```

The idea is that as long as you define the data with its API, Paris creates everything required to fetch (or save, or delete) that data and return it as class instances, rather than raw JSON.

[See more options for configuring an Entity](https://microsoft.github.io/paris/interfaces/entityconfig.html)

## API standardization

To continue the example above, fetching all todo items for the example Todo app is done through the following API call:
`/api/todo`

But in order to abstract that, so developers don't have to look up the API URL (and any parameters, if required, such as page, order, filter, etc), we create a service method and wrap the HTTP call:

```typescript
// Example WITHOUT Paris!

class TodoService{
    getTodoItems():Promise<TodoItem[]> {
        return fetch('/api/todo')
            .then(data => data.map(item => new TodoItem(item)));
    }
}
```

If we assume authentication is solved (a cookie might be set in advance), the above should be fine. However, as our app grows, we'll need more and more of these methods, at least one for each data type.
For example, we'd need `getTodoLists` to get all the todo lists, `saveTodoItem` to create a todo item or update one, `deleteTodoItem` for deleting one, etc.

Paris eliminates the need to define all these methods, since all CRUD operations are built into the library.


## Models

Per the Domain Driven Design definition, there are two types of models which Paris allows to define:

- **Entity** - A model which has identity, it has a life in its own context. It makes sense, for example, to ask the backend for an Entity by its ID. In an SQL implementation, you'd expect to have a table for an Entity. For example, a User is an entity, since it has an ID.
- **Value object** - A model which only exists in the context of an entity. Value objects may be sub-models of entities (or other value objects), but it doesn't make sense to request a value object from the backend on its own. Value objects are retrieved either as properties inside other models or as relations of other models.

Entities and value objects are implemented in Paris using TypeScript classes, decorated by Paris' Entity or ValueObject decorators. Example:

```typescript
@Entity({
    singularName: "User",
    pluralName: "Users",
    endpoint: "users"
})
export class User extends EntityModelBase{
    @EntityField()
    name:string;

    @EntityField()
    lastLogin:Login;
}
```

The above Entity contains a sub-model named Login. Its definition is as follows:

```typescript
@ValueObject({
    singularName: "Login",
    pluralName: "Logins"
})
export class Login extends ModelBase{
    @EntityField()
    date:Date;
}
```

When a User model is retrieved by Paris, data will be fetched by HTTP GET from /users, then an instance of User is created, which also includes an instance of Login in the User's `lastLogin` property.

### Entity fields

Properties in model classes that correspond to data model properties should be decorated with the `EntityField` decorator. When Paris creates a model, it looks for these decorator properties and assigns the proper value to the model instance.

The `EntityField` decorator may specify how to match the raw data to the model's property. Consider the following user data:

```json
{
    "name": "John",
    "age": 30
}
```

And an entity that contains the following EntityFields:

```typescript
@EntityField()
name:string;

@EntityField()
age:number;

@EntityField({
    data: "age",
    parse: age => new Date().getFullYear - age
})
yearOfBirth:number;

@EntityField({ defaultValue: false })
isMarried:boolean;
```

The resulting model will have the following properties:
```javascript
{
    name: 'John',
    age: 30,
    yearOfBirth: 1988, // Assuming we're in 2018
    isMarried: false
}
```

[See more options for configuring Entity fields](https://microsoft.github.io/paris/interfaces/fieldconfig.html)

## Aggregate roots

In DDD, the model returned from a query is called an *aggregate root*. In the example above, Login is a sub-model of User. Login may also contain any number of sub-models, so essentially, all models are treated as model trees (or '*aggregates*'). The top-most, or root of a model, is the *aggregate root*. So, in the User example, User is the aggregate root and Login is a sub-model.

Paris manages the creation of aggregates by fetching or instantiating any required sub-models. Let's continue the User example to illustrate this, by adding a UserType model and define an EntityField in User of that type:

```typescript
@Entity({
    singularName: "User type",
    pluralName: "User types",
    endpoint: "users/types",
    loadAll: true
})
export class UserType extends EntityModelBase{
    @EntityField()
    name:string;

    @EntityField({ defaultValue: false })
    isAdmin:boolean;
}

@Entity({ … })
export class User extends EntityModelBase{
    …

    @EntityField()
    type:UserType;
}
```

The desired result here is that when a User is created, it'll have in its `type` property an instance of UserType. However, it's important that all Users that have the same type point to the same instance, so for two Users that have the same type, the following is true:

```typescript
user1.type === user2.type
```

Now, when Paris creates a User model, it expects the `type` property of the data returned from the backend to have a value of an ID for a known UserType. Example:

First, we request a User by ID:
```typescript
paris.getItemById(User, 'user1').subscribe(user => console.log('Got user!', user));
```

Paris fetches the data as defined in the User endpoint:
`GET /api/users/user1`:
```json
{
    "id": "user1",
    "name": "Yossi Kolesnicov",
    "type": "admin",
    "lastLogin": 1532358409045
}
```

Then, Paris models the data into a User aggregate root. However, when it reaches the point when the type EntityField should be modeled, it finds the string 'admin' in the data. Since UserType is a known Paris Entity, however, and Paris knows how to fetch it, it's fetched from backend. Notice here the `loadAll` specified in the UserType Entity configuration - `loadAll` means that in the case any entity (or all entities) of this type are fetched from the backend, they should be cached by Paris, and thereafter always returned from cache, so what happens next is that Paris fetches all user types:

`GET /api/user/types`
```json
[
    {
        "id": "readonly",
        "name": "Readonly user",
        "isAdmin": false
    },
    {
        "id": "admin",
        "name": "Admin user",
        "isAdmin": true
    }
]
```

This array is modeled into an array of *UserType*s and cached by Paris. Now that Paris got the data for all UserTypes, the type property of our User can be set to the UserType instance with id of 'admin'.

The `lastLogin` property is also modeled, but since this is a native data type (`Date`), it's just parsed into a Date object.

Finally, the User aggregate root is returned by the Observable.




