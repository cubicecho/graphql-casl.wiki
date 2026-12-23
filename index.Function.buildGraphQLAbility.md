# Function: buildGraphQLAbility()

```ts
function buildGraphQLAbility<TSubjectMap>(rules, options?): GraphQLAbility<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:125](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/graphqlAbility.ts#L125)

Reconstructs a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility) from previously-stored [GraphQLRule](../wiki/index.TypeAlias.GraphQLRule)s
— the path for loading rules persisted in a database (and caching them) at app
start. Applies `__typename` detection (the mongo conditions matcher is built in).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Parameters

### rules

[`GraphQLRule`](../wiki/index.TypeAlias.GraphQLRule)\<`TSubjectMap`\>[]

The stored rules.

### options?

`Partial`\<`AbilityOptionsOf`\<[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>\>\>

Extra CASL ability options to override or extend the defaults.

## Returns

[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>

The ability.

## Example

```ts
const rules: GraphQLRule<AppSubjectMap>[] = await db.loadPermissionRules();
const ability = buildGraphQLAbility<AppSubjectMap>(rules);
```
