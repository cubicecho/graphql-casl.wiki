# Type Alias: RequireCanBare\<TSubjectMap\>

```ts
type RequireCanBare<TSubjectMap> = <K>(action, subject, getSubjectData?, options?) => CheckableRule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:276](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L276)

The rule builder returned by [createCan](../wiki/index.Function.createCan) when no `buildSubject` tagger is provided.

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

## Remarks

Only bare-subject checks are possible: without a tagger, a built subject has no `__typename` and CASL
cannot classify it.
