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
- `rules` — the `graphql-middleware` rule layer (`Rule`, `PermissionsMap`, `accept`, `deny`)
- `ability` — CASL `Action`/`Actions`/`AppAbility`/`abilityOptions`
- `subjects` — `createSubjects` / `createTyped`
- `createCan` — the factory tying abilities to rules

## Type Aliases

- [AbilityLike](TypeAlias.AbilityLike.md)
- [Action](TypeAlias.Action.md)
- [AppAbility](TypeAlias.AppAbility.md)
- [ArgsOf](TypeAlias.ArgsOf.md)
- [ContextOf](TypeAlias.ContextOf.md)
- [ParentOf](TypeAlias.ParentOf.md)
- [PermissionsMap](TypeAlias.PermissionsMap.md)
- [Rule](TypeAlias.Rule.md)
- [SubjectMap](TypeAlias.SubjectMap.md)
- [SubjectName](TypeAlias.SubjectName.md)

## Variables

- [abilityOptions](Variable.abilityOptions.md)
- [accept](Variable.accept.md)
- [Actions](Variable.Actions.md)
- [deny](Variable.deny.md)

## Functions

- [createCan](Function.createCan.md)
- [createSubjects](Function.createSubjects.md)
- [createTyped](Function.createTyped.md)
