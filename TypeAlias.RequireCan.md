# Type Alias: RequireCan

```ts
type RequireCan = <TArgs>(action, subject, getSubjectData?) => Rule;
```

Defined in: [createCan.ts:16](https://github.com/vantreeseba/graphql-casl/blob/260d2dd6fa3985c005c9e399a2a25f3998dd8f83/src/createCan.ts#L16)

The rule builder returned by [createCan](../wiki/Function.createCan) when a `buildSubject` tagger is
provided. Supports both bare-subject checks and condition objects derived from
resolver args via `getSubjectData`.

## Type Parameters

### TArgs

`TArgs` *extends* `Record`\<`string`, `unknown`\> = `Record`\<`string`, `unknown`\>

The resolver's args type, used to type `getSubjectData`.

## Parameters

### action

[`Action`](../wiki/TypeAlias.Action)

### subject

`string`

### getSubjectData?

(`args`) => `Record`\<`string`, `unknown`\>

## Returns

[`Rule`](../wiki/TypeAlias.Rule)
