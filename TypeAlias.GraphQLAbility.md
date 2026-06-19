# Type Alias: GraphQLAbility\<TSubjectMap\>

```ts
type GraphQLAbility<TSubjectMap> = MongoAbility<GraphQLAbilities<TSubjectMap>>;
```

Defined in: [graphqlAbility.ts:49](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/graphqlAbility.ts#L49)

A CASL [MongoAbility](https://casl.js.org) whose conditions are
statically typed against your schema. `can('update', 'Note', { userId })` only
accepts fields that exist on `Note`, and conditions use the standard CASL
mongo-query operators (`$eq`/`$ne`/`$in`/`$nin`/`$gt`/`$gte`/`$lt`/`$lte`/…).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
