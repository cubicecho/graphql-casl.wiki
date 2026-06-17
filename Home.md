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

- [AbilityLike](type-aliases/AbilityLike.md)
- [Action](type-aliases/Action.md)
- [AppAbility](type-aliases/AppAbility.md)
- [ArgsOf](type-aliases/ArgsOf.md)
- [ContextOf](type-aliases/ContextOf.md)
- [ParentOf](type-aliases/ParentOf.md)
- [PermissionsMap](type-aliases/PermissionsMap.md)
- [Rule](type-aliases/Rule.md)
- [SubjectMap](type-aliases/SubjectMap.md)
- [SubjectName](type-aliases/SubjectName.md)

## Variables

- [abilityOptions](variables/abilityOptions.md)
- [accept](variables/accept.md)
- [Actions](variables/Actions.md)
- [deny](variables/deny.md)

## Functions

- [createCan](functions/createCan.md)
- [createSubjects](functions/createSubjects.md)
- [createTyped](functions/createTyped.md)
