# Type Alias: RequireCanOnResult\<TSubjectMap\>

```ts
type RequireCanOnResult<TSubjectMap> = <K, TResult, TParent>(action, subject, getSubjectData?) => Rule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:257](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L257)

Builds a rule that runs the resolver first and authorizes what it returned.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

### TResult

`TResult` = `unknown`

### TParent

`TParent` = `unknown`

## Parameters

### action

[`Action`](../wiki/index.TypeAlias.Action)

### subject

`K`

### getSubjectData?

(`result`, `parent`) => `Partial`\<`TSubjectMap`\[`K`\]\>

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule)

## Remarks

Every record of a list must pass or the whole field is denied, and `null` is returned as it is.
`getSubjectData` receives each record, for a wrapper or a projection. **The resolver runs before the
check**, so the rule refuses a root mutation field without running it, and the combinators reject it.

## Example

```ts
Query: {
  // authorizes the Note the resolver loaded, not `args.id`
  note: canUser.onResult(Actions.read, Subject.Note),
},
```
