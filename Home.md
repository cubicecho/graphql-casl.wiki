# @vantreeseba/graphql-casl

graphql-casl — generic CASL permissions middleware for GraphQL resolvers.

Everything here is schema-agnostic: pass your own generated `Resolvers` /
`ResolversTypes` to the type helpers and you get a fully-derived subject
union without any manual type listing. The runtime helpers (`createCan`,
`createTyped`, `createSubjects`, `accept`, `deny`) are bound to your app's
context shape and ability builder at call time.

Abilities are statically typed: derive a [GraphQLAbility](../wiki/TypeAlias.GraphQLAbility) from your
`SubjectMap` and build it with [createGraphQLAbility](../wiki/Function.createGraphQLAbility) (or rehydrate
stored rules with [buildGraphQLAbility](../wiki/Function.buildGraphQLAbility)). Conditions use CASL's standard
mongo-query operators (`$eq`/`$in`/`$gt`/…); subjects are detected via `__typename`.

Modules:
- `schemaTypes` — type helpers derived from generated `Resolvers`/`ResolversTypes`
- `rules` — the `graphql-middleware` rule layer (`Rule`, `PermissionsMap`, `applyPermissions`, `accept`, `deny`)
- `ability` — CASL `Action` / `Actions` / `AbilityLike`
- `graphqlAbility` — the schema-typed `GraphQLAbility` / `createGraphQLAbility` / `buildGraphQLAbility`
- `subjects` — `createSubjects` / `createTyped`
- `createCan` — the factory tying abilities to rules

## Type Aliases

- [AbilityLike](../wiki/TypeAlias.AbilityLike)
- [Action](../wiki/TypeAlias.Action)
- [ArgsOf](../wiki/TypeAlias.ArgsOf)
- [BuildSubject](../wiki/TypeAlias.BuildSubject)
- [ContextOf](../wiki/TypeAlias.ContextOf)
- [GraphQLAbilities](../wiki/TypeAlias.GraphQLAbilities)
- [GraphQLAbility](../wiki/TypeAlias.GraphQLAbility)
- [GraphQLAbilityOptions](../wiki/TypeAlias.GraphQLAbilityOptions)
- [GraphQLRule](../wiki/TypeAlias.GraphQLRule)
- [ParentOf](../wiki/TypeAlias.ParentOf)
- [PermissionsMap](../wiki/TypeAlias.PermissionsMap)
- [RequireCan](../wiki/TypeAlias.RequireCan)
- [RequireCanBare](../wiki/TypeAlias.RequireCanBare)
- [Rule](../wiki/TypeAlias.Rule)
- [SubjectMap](../wiki/TypeAlias.SubjectMap)
- [SubjectName](../wiki/TypeAlias.SubjectName)

## Variables

- [accept](../wiki/Variable.accept)
- [Actions](../wiki/Variable.Actions)
- [deny](../wiki/Variable.deny)

## Functions

- [applyPermissions](../wiki/Function.applyPermissions)
- [buildGraphQLAbility](../wiki/Function.buildGraphQLAbility)
- [createCan](../wiki/Function.createCan)
- [createGraphQLAbility](../wiki/Function.createGraphQLAbility)
- [createSubjects](../wiki/Function.createSubjects)
- [createTyped](../wiki/Function.createTyped)
