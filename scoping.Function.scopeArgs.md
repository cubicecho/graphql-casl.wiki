# Function: scopeArgs()

```ts
function scopeArgs<TSubjectMap, K, TFilter>(
   requireCan, 
   action, 
   subject, 
   options): Rule;
```

Defined in: [packages/graphql-casl/src/scoping.ts:96](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/scoping.ts#L96)

A rule that narrows a field's filter argument to the rows the caller may `action`.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

### K

`K` *extends* `string`

### TFilter

`TFilter`

The dialect's filter type.

## Parameters

### requireCan

[`Scopable`](../wiki/scoping.TypeAlias.Scopable)\<`TSubjectMap`\>

The builder `createCan` returned; its authentication check and ability are reused.

### action

[`Action`](../wiki/index.TypeAlias.Action)

The action to scope for, e.g. `Actions.read`.

### subject

`K`

The subject name whose rows are being filtered, e.g. `'Note'`.

### options

[`ScopeOptions`](../wiki/scoping.Interface.ScopeOptions)\<`TFilter`\>

The dialect and where to put the filter.

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule)

A rule; not checkable.

## Throws

If `requireCan` is not from `createCan`, or `onDenyAll: 'nothing'` has no `adapter.nothing`.

## Remarks

It decides by rewriting arguments and calling the resolver, so the combinators reject it. Use `wrap` to
put a gate in front of it or to stack it with `onResult`.

## Example

```ts
import { scopeArgs } from '@vantreeseba/graphql-casl/scoping';

const permissions = {
  Query: {
    notes: scopeArgs(canUser, Actions.read, 'Note', { adapter: drizzleAdapter }),
  },
};
```
