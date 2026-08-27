# Interface: RequireCan()\<TSubjectMap\>

Defined in: [packages/graphql-casl/src/createCan.ts:147](https://github.com/cubicecho/graphql-casl/blob/c8eeb61f82b06eebeb162169e2fe83a1ef159805/packages/graphql-casl/src/createCan.ts#L147)

The rule builder returned by [createCan](../wiki/index.Function.createCan) when a `buildSubject` tagger is
provided. Supports both bare-subject checks and condition checks where the
subject instance is built from resolver args via `getSubjectData`.

The subject name `K` narrows `getSubjectData`'s return to that subject's fields
(`Partial<TSubjectMap[K]>`); annotate `getSubjectData`'s `args` parameter with
your generated `*Args` type to type the extraction end to end.

`getSubjectData` also receives the resolver's `parent`, which is what a
field-level rule needs — "read `User.email` only when it is your own user" is a
condition on the parent `User`, not on the field's args. Annotate it with
`ParentOf<UserResolvers['email']>` to type it. See the caveat on
[createCan](../wiki/index.Function.createCan) about resolvers that project by selection set.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

```ts
RequireCan<K, TArgs, TParent>(
   action, 
   subject, 
   getSubjectData?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:148](https://github.com/cubicecho/graphql-casl/blob/c8eeb61f82b06eebeb162169e2fe83a1ef159805/packages/graphql-casl/src/createCan.ts#L148)

The rule builder returned by [createCan](../wiki/index.Function.createCan) when a `buildSubject` tagger is
provided. Supports both bare-subject checks and condition checks where the
subject instance is built from resolver args via `getSubjectData`.

The subject name `K` narrows `getSubjectData`'s return to that subject's fields
(`Partial<TSubjectMap[K]>`); annotate `getSubjectData`'s `args` parameter with
your generated `*Args` type to type the extraction end to end.

`getSubjectData` also receives the resolver's `parent`, which is what a
field-level rule needs — "read `User.email` only when it is your own user" is a
condition on the parent `User`, not on the field's args. Annotate it with
`ParentOf<UserResolvers['email']>` to type it. See the caveat on
[createCan](../wiki/index.Function.createCan) about resolvers that project by selection set.

## Type Parameters

### K

`K` *extends* `string`

### TArgs

`TArgs` *extends* `Record`\<`string`, `unknown`\> = `Record`\<`string`, `unknown`\>

### TParent

`TParent` = `unknown`

## Parameters

### action

[`Action`](../wiki/index.TypeAlias.Action)

### subject

`K`

### getSubjectData?

(`args`, `parent`) => `Partial`\<`TSubjectMap`\[`K`\]\>

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Properties

### fields

```ts
readonly fields: RequireCanFields<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/createCan.ts:171](https://github.com/cubicecho/graphql-casl/blob/c8eeb61f82b06eebeb162169e2fe83a1ef159805/packages/graphql-casl/src/createCan.ts#L171)

Builds one rule that guards **every field of a type**, using CASL's
field-level permissions.

#### See

[RequireCanFields](../wiki/index.TypeAlias.RequireCanFields)

***

### onResult

```ts
readonly onResult: RequireCanOnResult<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/createCan.ts:163](https://github.com/cubicecho/graphql-casl/blob/c8eeb61f82b06eebeb162169e2fe83a1ef159805/packages/graphql-casl/src/createCan.ts#L163)

Builds a rule that authorizes the **resolved value** instead of the args.

#### See

[RequireCanOnResult](../wiki/index.TypeAlias.RequireCanOnResult)
