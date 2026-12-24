# Interface: LeafCondition

Defined in: [packages/graphql-casl/src/conditions.ts:50](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L50)

One comparison, flattened out of a condition object.

## Properties

### operator

```ts
readonly operator: LeafOperator;
```

Defined in: [packages/graphql-casl/src/conditions.ts:54](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L54)

The comparison to apply. A bare value is reported as `$eq`.

***

### path

```ts
readonly path: readonly string[];
```

Defined in: [packages/graphql-casl/src/conditions.ts:52](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L52)

The field being compared, split on `.`: `'author.id'` arrives as `['author', 'id']`.

***

### value

```ts
readonly value: unknown;
```

Defined in: [packages/graphql-casl/src/conditions.ts:59](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L59)

The right-hand side, as written on the rule. For `$elemMatch` it is the nested condition object,
which is not walked.
