# Type Alias: RequireCan

```ts
type RequireCan = <TArgs>(action, subject, getSubjectData?) => Rule;
```

Defined in: [createCan.ts:16](https://github.com/vantreeseba/graphql-casl/blob/6e1b7458c6d6224f3c2fd32bf203d5688e5e0f5a/src/createCan.ts#L16)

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
