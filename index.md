# index

graphql-casl — generic CASL permissions middleware for GraphQL resolvers.

## Remarks

Everything here is schema-agnostic: pass your own generated `Resolvers` /
`ResolversTypes` to the type helpers and you get a fully-derived subject
union without any manual type listing. The runtime helpers (`createCan`,
`createTyped`, `subjectsOf`, `accept`, `deny`) are bound to your app's
context shape and ability builder at call time.

Abilities are statically typed: derive a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility) from your
`SubjectMap` and build it with [createGraphQLAbility](../wiki/index.Function.createGraphQLAbility) (or rehydrate
stored rules with [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility)). Conditions use CASL's standard
mongo-query operators (`$eq`/`$in`/`$gt`/…); subjects are detected via `__typename`.

Modules:
- `schemaTypes` — type helpers derived from generated `Resolvers`/`ResolversTypes`
- `rules` — the `graphql-middleware` rule layer (`Rule`, `PermissionsMap`, `accept`, `deny`)
- `applyPermissions` — validates a map against the schema and applies it
- `validateArgs` — argument validation as a rule, via any Standard Schema validator
- `validateGraphQLRules` — validates stored ability rules against the schema
- `ability` — CASL `Action` / `Actions` / `AbilityLike`
- `graphqlAbility` — the schema-typed `GraphQLAbility` / `createGraphQLAbility` / `buildGraphQLAbility`
- `subjects` — `subjectsOf` / `createTyped` (and deprecated `createSubjects`)
- `createCan` — the factory tying abilities to rules
- `grants` — granted scopes: `grants` / `granted`, a parent's decision reused by its fields

## Namespaces

- [StandardSchemaV1](../wiki/index.Namespace.StandardSchemaV1)

## Classes

- [PermissionsError](../wiki/index.Class.PermissionsError)

## Interfaces

- [AdapterCore](../wiki/index.Interface.AdapterCore)
- [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions)
- [ArgumentIssue](../wiki/index.Interface.ArgumentIssue)
- [CanRuleOptions](../wiki/index.Interface.CanRuleOptions)
- [CheckableRule](../wiki/index.Interface.CheckableRule)
- [CreateCanOptions](../wiki/index.Interface.CreateCanOptions)
- [LeafAdapter](../wiki/index.Interface.LeafAdapter)
- [LeafCondition](../wiki/index.Interface.LeafCondition)
- [RequireCan](../wiki/index.Interface.RequireCan)
- [RuleOptions](../wiki/index.Interface.RuleOptions)
- [SkeletonAdapter](../wiki/index.Interface.SkeletonAdapter)
- [StandardSchemaV1](../wiki/index.Interface.StandardSchemaV1)
- [ValidateArgsOptions](../wiki/index.Interface.ValidateArgsOptions)
- [ValidateGraphQLRulesOptions](../wiki/index.Interface.ValidateGraphQLRulesOptions)

## Type Aliases

- [AbilityLike](../wiki/index.TypeAlias.AbilityLike)
- [AccessibleFilter](../wiki/index.TypeAlias.AccessibleFilter)
- [Action](../wiki/index.TypeAlias.Action)
- [AnyResolvers](../wiki/index.TypeAlias.AnyResolvers)
- [ArgsOf](../wiki/index.TypeAlias.ArgsOf)
- [BuildSubject](../wiki/index.TypeAlias.BuildSubject)
- [CacheKey](../wiki/index.TypeAlias.CacheKey)
- [CacheMode](../wiki/index.TypeAlias.CacheMode)
- [Check](../wiki/index.TypeAlias.Check)
- [ContextOf](../wiki/index.TypeAlias.ContextOf)
- [DenialMode](../wiki/index.TypeAlias.DenialMode)
- [DenialReport](../wiki/index.TypeAlias.DenialReport)
- [FallbackError](../wiki/index.TypeAlias.FallbackError)
- [FilterAdapter](../wiki/index.TypeAlias.FilterAdapter)
- [GraphQLAbilities](../wiki/index.TypeAlias.GraphQLAbilities)
- [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility)
- [GraphQLAbilityOptions](../wiki/index.TypeAlias.GraphQLAbilityOptions)
- [GraphQLRule](../wiki/index.TypeAlias.GraphQLRule)
- [LeafOperator](../wiki/index.TypeAlias.LeafOperator)
- [ParentOf](../wiki/index.TypeAlias.ParentOf)
- [PermissionResolver](../wiki/index.TypeAlias.PermissionResolver)
- [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap)
- [RequireCanBare](../wiki/index.TypeAlias.RequireCanBare)
- [RequireCanFields](../wiki/index.TypeAlias.RequireCanFields)
- [RequireCanOnResult](../wiki/index.TypeAlias.RequireCanOnResult)
- [Rule](../wiki/index.TypeAlias.Rule)
- [RuleResult](../wiki/index.TypeAlias.RuleResult)
- [SubjectMap](../wiki/index.TypeAlias.SubjectMap)
- [SubjectName](../wiki/index.TypeAlias.SubjectName)
- [Subjects](../wiki/index.TypeAlias.Subjects)
- [UnconditionedSubjectMode](../wiki/index.TypeAlias.UnconditionedSubjectMode)
- [ValidatedArgs](../wiki/index.TypeAlias.ValidatedArgs)
- [Wildcard](../wiki/index.TypeAlias.Wildcard)

## Variables

- [accept](../wiki/index.Variable.accept)
- [Actions](../wiki/index.Variable.Actions)
- [AUTHORIZATION\_ERRORS\_EXTENSION](../wiki/index.Variable.AUTHORIZATION_ERRORS_EXTENSION)
- [BAD\_USER\_INPUT](../wiki/index.Variable.BAD_USER_INPUT)
- [CacheMode](../wiki/index.Variable.CacheMode)
- [DenialMode](../wiki/index.Variable.DenialMode)
- [DenialReport](../wiki/index.Variable.DenialReport)
- [deny](../wiki/index.Variable.deny)
- [UNAUTHORIZED\_FIELD\_OR\_TYPE](../wiki/index.Variable.UNAUTHORIZED_FIELD_OR_TYPE)
- [UnconditionedSubjectMode](../wiki/index.Variable.UnconditionedSubjectMode)
- [WILDCARD](../wiki/index.Variable.WILDCARD)

## Functions

- [accessibleBy](../wiki/index.Function.accessibleBy)
- [and](../wiki/index.Function.and)
- [applyPermissions](../wiki/index.Function.applyPermissions)
- [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility)
- [chain](../wiki/index.Function.chain)
- [createCan](../wiki/index.Function.createCan)
- [createGraphQLAbility](../wiki/index.Function.createGraphQLAbility)
- [~~createSubjects~~](../wiki/index.Function.createSubjects)
- [createTyped](../wiki/index.Function.createTyped)
- [granted](../wiki/index.Function.granted)
- [grants](../wiki/index.Function.grants)
- [isAction](../wiki/index.Function.isAction)
- [isCheckableRule](../wiki/index.Function.isCheckableRule)
- [not](../wiki/index.Function.not)
- [or](../wiki/index.Function.or)
- [race](../wiki/index.Function.race)
- [reportDenials](../wiki/index.Function.reportDenials)
- [resolvePermissions](../wiki/index.Function.resolvePermissions)
- [rule](../wiki/index.Function.rule)
- [subjectsOf](../wiki/index.Function.subjectsOf)
- [validateArgs](../wiki/index.Function.validateArgs)
- [validateGraphQLRules](../wiki/index.Function.validateGraphQLRules)
- [validatePermissions](../wiki/index.Function.validatePermissions)
- [wrap](../wiki/index.Function.wrap)
