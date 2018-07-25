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
