# Type Alias: RequireCanBare\<TSubjectMap\>

```ts
type RequireCanBare<TSubjectMap> = <K>(action, subject, getSubjectData?, options?) => CheckableRule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:343](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/createCan.ts#L343)

The rule builder returned by [createCan](../wiki/index.Function.createCan) when no `buildSubject` tagger is
provided. Only bare-subject checks are possible: `getSubjectData` is omitted
because, without a tagger, the built subject would carry no `__typename`, so
CASL could not classify it and every conditioned check would silently fail.
Pass a `buildSubject` to `createCan` to unlock condition checks.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

## Parameters

### action

[`Action`](../wiki/index.TypeAlias.Action)

### subject

`K`

### getSubjectData?

`undefined`

### options?

[`CanRuleOptions`](../wiki/index.Interface.CanRuleOptions)

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)
