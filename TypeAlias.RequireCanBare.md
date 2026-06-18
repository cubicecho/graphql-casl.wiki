# Type Alias: RequireCanBare

```ts
type RequireCanBare = (action, subject) => Rule;
```

Defined in: [createCan.ts:29](https://github.com/vantreeseba/graphql-casl/blob/9516676a12fa4b5e9757f518dc6a2965e4a09585/src/createCan.ts#L29)

The rule builder returned by [createCan](../wiki/Function.createCan) when no `buildSubject` tagger is
provided. Only bare-subject checks are possible: `getSubjectData` is omitted
because, without a tagger, the condition object would carry no `__typename`,
so CASL could not classify the subject and every conditioned check would
silently fail. Pass a `buildSubject` to `createCan` to unlock conditions.

## Parameters

### action

[`Action`](../wiki/TypeAlias.Action)

### subject

`string`

## Returns

[`Rule`](../wiki/TypeAlias.Rule)
