# Function: buildGraphQLAbility()

```ts
function buildGraphQLAbility<TSubjectMap>(rules, options?): GraphQLAbility<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:115](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/graphqlAbility.ts#L115)

Rebuilds a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility) from stored [GraphQLRule](../wiki/index.TypeAlias.GraphQLRule)s, with `__typename` detection.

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
