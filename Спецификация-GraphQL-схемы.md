## ServerError

В корне Query должна быть query `serverError: ServerError!`. `ServerError` - enum со всеми возможными ошибками сервера (бэкенда). Пример:
```
enum ServerError {
INTERNAL_SERVER_ERROR
NOT_FOUND
REFERENTIAL_INTEGRITY_CONSTRAINT_VIOLATION
}
```
Это нужно для пробрасывания возможных ошибок на фронт.

## EntityQueryModule

В корне Query для каждой сущности создается query `entity: EntityQueryModule!`.

```
type EntityQueryModule {
    one(id: ID!): Entity!
    many(sort: EntitySort, pagination: PaginationParams, filter: BookFilter): EntityListModule!
}

type EntityListModule {
    items: [Entity!]!
    pagination: Pagination!
}

type Pagination {
    totalCount: Int!
    findCount: Int!
}

type EntitySort {
    fields: [EntityFieldSort!]
}

type EntityFieldSort {
    type: SortType
    field: EntitySortField!
}

enum SortType {
    ASC
    DESC
}

enum EntitySortField {
    id
    # Other self fields
}

type PaginationParams {
    offset: Int
    limit: Int
    # May be extended to contain cursor
}

type EntityFilter {
    fields: EntityFieldsFilter
}

type EntityFieldsFilter {
    id: IdFilter
}

type IdFilter {
    list: [ID!]
}
```

## IdentifiableEntity

Тип используется для указания связей при создании или обновлении.

```
type IdentifiableEntity {
    id: ID!
}
```

## EntityMutationModule

В корне Mutation для каждой сущности создается mutation `entity: EntityMutationModule!`.

```
type EntityMutationModule {
    create: EntityCreate!
    update: EntityUpdate!
    delete: EntityDelete!
}
```

### Create

```
type EntityCreate {
    one(data: EntityCreateData!): Entity!
}

type EntityCreateData {
    # Self fields, usually required
    relations: EntityCreateDataRelations!
}

type EntityCreateDataRelations {
    # Relation fields, usually required, i.e:
    tag: IdentifiableEntity!
}
```

### Update

```
type EntityUpdate {
    one(id: ID!, data: EntityUpdateData!): Entity!
}

type EntityUpdateData {
    # Self fields, usually optional
    relations: EntityUpdateDataRelations
}

type EntityUpdateDataRelations {
    # Relation fields, usually optional, i.e:
    tag: IdentifiableEntity
}
```

### Delete

```
type EntityDelete {
    one(id: ID!): Entity!
    many(ids: [ID!]!): [Entity!]!
}
```