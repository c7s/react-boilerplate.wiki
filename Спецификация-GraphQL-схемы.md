## ServerError

В корне Query должна быть query `serverError: ServerError!`. `ServerError` - enum со всеми возможными ошибками сервера (бэкенда). Пример:
```graphql
enum ServerError {
    INTERNAL_SERVER_ERROR
    NOT_FOUND
    REFERENTIAL_INTEGRITY_CONSTRAINT_VIOLATION
}
```
Это нужно для пробрасывания возможных ошибок на фронт.

## Entity

Любая сущность может состоять из собственных полей и отношений. Отношения выносятся в поле relations. Любая сущность, кроме глобальной, должна иметь id.

```graphql
type Entity {
    id: ID!
    relations: EntityRelations!
}

type EntityRelations {
    otherEntity: OtherEntity!
}
```

При таком подходе к отношениям доступ к ним очевиден для программиста, и он может не запрашивать отношения, если они не нужны, таким образом уменьшая нагрузку на бэкенд.

## EntityQueryModule

В корне Query для каждой сущности создается query `entity: EntityQueryModule!`.

```graphql
type EntityQueryModule {
    one(id: ID!): Entity!
    many(sort: EntitySort,
         pagination: PaginationParams,
         filter: BookFilter
    ): EntityListModule!
}

type EntityListModule {
    items: [Entity!]!
    pagination: Pagination!
}

type Pagination {
    # Общее число сущностей
    totalCount: Int!
    # Число сущностей с учетом фильтров
    findCount: Int!
}

type EntitySort {
    # Сортировка по собственным полям. Порядок в массиве определяет приоритет.
    fields: [EntityFieldSort!]
    relations: EntityRelationsSort
}

type EntityRelationsSort {
    otherEntity: [OtherEntitySort!]
}

type EntityFieldSort {
    # По умолчанию ASC
    order: SortOrder
    field: EntitySortField!
}

enum SortOrder {
    ASC
    DESC
}

# Собственные поля сущности, по которым можно сортировать
enum EntitySortField {
    id
}

type PaginationParams {
    # Сколько сущностей нужно пропустить, по умолчанию 0
    offset: Int
    # Число сущностей на странице, по умолчанию - разумное значение
    limit: Int
    # Можно добавить cursor
}

type EntityFilter {
    # Фильтр по собственным полям
    fields: EntityFieldsFilter
    relations: EntityRelationsFilter
}

type EntityRelationsFilter {
    otherEntity: OtherEntityFilter
}

type EntityFieldsFilter {
    id: IdFilter
}

# Потенциально очень сложный тип. Расширять по мере необходимости и единообразно.
type IdFilter {
    # Вернуть сущности, где id содержатся в списке
    list: [ID!]
    # Можно добавить другие типы фильтрации (интервал, полное/частичное совпадение),
    # исключение всех/одного фильтров
    # Можно переносить значение во вложенный объект (через юнион)
    # и добавлять модификаторы фильтра (exclude, isUnion (aka or))
}
```

## IdentifiableEntity

Тип используется для указания связей при создании или обновлении.

```graphql
type IdentifiableEntity {
    id: ID!
}
```

## EntityMutationModule

В корне Mutation для каждой сущности создается mutation `entity: EntityMutationModule!`.

```graphql
type EntityMutationModule {
    create: EntityCreate!
    update: EntityUpdate!
    delete: EntityDelete!
}
```

### Create

```graphql
type EntityCreate {
    one(data: EntityCreateData!): Entity!
}

type EntityCreateData {
    # Self fields, usually required
    relations: EntityCreateDataRelations!
}

type EntityCreateDataRelations {
    # Relation fields, usually required, i.e:
    otherEntity: IdentifiableEntity!
}
```

### Update

```graphql
type EntityUpdate {
    one(id: ID!, data: EntityUpdateData!): Entity!
}

type EntityUpdateData {
    # Self fields, usually optional
    relations: EntityUpdateDataRelations
}

type EntityUpdateDataRelations {
    # Relation fields, usually optional, i.e:
    otherEntity: IdentifiableEntity
}
```

### Delete

```graphql
type EntityDelete {
    one(id: ID!): Entity!
    many(ids: [ID!]!): [Entity!]!
}
```

## Расширение схемы

В целом, следует придерживаться следующего правила: все, что не относится напрямую к сущности, записывается в отдельное поле или аргумент `extensions` на любом уровне вложенности.