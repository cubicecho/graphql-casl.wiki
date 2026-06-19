# Function: buildGraphQLAbility()

```ts
function buildGraphQLAbility<TSubjectMap>(rules, options?): GraphQLAbility<TSubjectMap>;
```

Defined in: [graphqlAbility.ts:117](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/graphqlAbility.ts#L117)

Reconstructs a [GraphQLAbility](../wiki/TypeAlias.GraphQLAbility) from previously-stored [GraphQLRule](../wiki/TypeAlias.GraphQLRule)s
— the path for loading rules persisted in a database (and caching them) at app
start. Applies `__typename` detection (the mongo conditions matcher is built in).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Parameters

### rules

[`GraphQLRule`](../wiki/TypeAlias.GraphQLRule)\<`TSubjectMap`\>[]

The stored rules.

### options?

`Partial`\<`AbilityOptionsOf`\<[`GraphQLAbility`](../wiki/TypeAlias.GraphQLAbility)\<`TSubjectMap`\>\>\>

Extra CASL ability options to override or extend the defaults.

## Returns

[`GraphQLAbility`](../wiki/TypeAlias.GraphQLAbility)\<`TSubjectMap`\>

## Example

```ts
const rules: GraphQLRule<AppSubjectMap>[] = await db.loadPermissionRules();
const ability = buildGraphQLAbility<AppSubjectMap>(rules);
```
