# Interface: RequireCan()\<TSubjectMap\>

Defined in: [packages/graphql-casl/src/createCan.ts:181](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L181)

The rule builder returned by [createCan](../wiki/index.Function.createCan) when a `buildSubject` tagger is provided.

## Remarks

Without `getSubjectData` the rule checks the bare subject name. With it, the rule checks an instance
built from the field's `args` and `parent`, so the ability's conditions apply. Annotate those with your
generated `*Args` type and `ParentOf<UserResolvers['email']>`; the return is checked against the
subject's fields.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

```ts
RequireCan<K, TArgs, TParent>(
   action, 
   subject, 
   getSubjectData?, 
   options?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:182](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L182)

The rule builder returned by [createCan](../wiki/index.Function.createCan) when a `buildSubject` tagger is provided.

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

### options?

[`CanRuleOptions`](../wiki/index.Interface.CanRuleOptions)

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Remarks

Without `getSubjectData` the rule checks the bare subject name. With it, the rule checks an instance
built from the field's `args` and `parent`, so the ability's conditions apply. Annotate those with your
generated `*Args` type and `ParentOf<UserResolvers['email']>`; the return is checked against the
subject's fields.

## Properties

### fields

```ts
readonly fields: RequireCanFields<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/createCan.ts:205](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L205)

Builds one rule that guards **every field of a type**, using CASL's field-level permissions.

#### See

[RequireCanFields](../wiki/index.TypeAlias.RequireCanFields)

***

### onResult

```ts
readonly onResult: RequireCanOnResult<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/createCan.ts:198](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L198)

Builds a rule that authorizes the **resolved value**.

#### See

[RequireCanOnResult](../wiki/index.TypeAlias.RequireCanOnResult)
