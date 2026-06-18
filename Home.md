# @vantreeseba/graphql-casl

graphql-casl — generic CASL permissions middleware for GraphQL resolvers.

Everything here is schema-agnostic: pass your own generated `Resolvers` /
`ResolversTypes` to the type helpers and you get a fully-derived subject
union without any manual type listing. The runtime helpers (`createCan`,
`createTyped`, `createSubjects`, `accept`, `deny`) are bound to your app's
context shape and ability builder at call time.

`AppAbility` uses `MongoAbility<[Action, any]>` because `__typename`-based
runtime subject detection cannot provide static condition typing without
CASL's `ForcedSubject`.

Modules:
- `schemaTypes` — type helpers derived from generated `Resolvers`/`ResolversTypes`
- `rules` — the `graphql-middleware` rule layer (`Rule`, `PermissionsMap`, `applyPermissions`, `accept`, `deny`)
- `ability` — CASL `Action`/`Actions`/`AppAbility`/`abilityOptions`
- `subjects` — `createSubjects` / `createTyped`
- `createCan` — the factory tying abilities to rules

## Type Aliases

- [AbilityLike](../wiki/TypeAlias.AbilityLike)
- [Action](../wiki/TypeAlias.Action)
- [AppAbility](../wiki/TypeAlias.AppAbility)
- [ArgsOf](../wiki/TypeAlias.ArgsOf)
- [ContextOf](../wiki/TypeAlias.ContextOf)
- [ParentOf](../wiki/TypeAlias.ParentOf)
- [PermissionsMap](../wiki/TypeAlias.PermissionsMap)
- [RequireCan](../wiki/TypeAlias.RequireCan)
- [RequireCanBare](../wiki/TypeAlias.RequireCanBare)
- [Rule](../wiki/TypeAlias.Rule)
- [SubjectMap](../wiki/TypeAlias.SubjectMap)
- [SubjectName](../wiki/TypeAlias.SubjectName)

## Variables

- [abilityOptions](../wiki/Variable.abilityOptions)
- [accept](../wiki/Variable.accept)
- [Actions](../wiki/Variable.Actions)
- [deny](../wiki/Variable.deny)

## Functions

- [applyPermissions](../wiki/Function.applyPermissions)
- [createCan](../wiki/Function.createCan)
- [createSubjects](../wiki/Function.createSubjects)
- [createTyped](../wiki/Function.createTyped)
