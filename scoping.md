# scoping

Argument scoping, `@vantreeseba/graphql-casl/scoping`: narrows a field's filter argument to the rows
the caller may read.

## Remarks

[scopeArgs](../wiki/scoping.Function.scopeArgs) is for resolvers you cannot edit, such as generated CRUD. Injected arguments **bypass
GraphQL's input coercion**, so a filter in the wrong dialect may be ignored and leave the field unscoped:
match the adapter to the argument's input type. It scopes the field you name, not the relation fields
below it.

## Interfaces

- [ScopeOptions](../wiki/scoping.Interface.ScopeOptions)

## Type Aliases

- [OnDenyAll](../wiki/scoping.TypeAlias.OnDenyAll)
- [Scopable](../wiki/scoping.TypeAlias.Scopable)

## Variables

- [OnDenyAll](../wiki/scoping.Variable.OnDenyAll)

## Functions

- [scopeArgs](../wiki/scoping.Function.scopeArgs)
