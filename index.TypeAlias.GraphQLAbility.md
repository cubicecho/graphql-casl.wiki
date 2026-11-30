# Type Alias: GraphQLAbility\<TSubjectMap\>

```ts
type GraphQLAbility<TSubjectMap> = MongoAbility<GraphQLAbilities<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:52](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/graphqlAbility.ts#L52)

A CASL [MongoAbility](https://casl.js.org) whose conditions are
statically typed against your schema. `can('update', 'Note', { userId })` only
accepts fields that exist on `Note`, and conditions use the standard CASL
mongo-query operators (`$eq`/`$ne`/`$in`/`$nin`/`$gt`/`$gte`/`$lt`/`$lte`/…).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
