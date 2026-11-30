# Interface: LeafCondition

Defined in: [packages/graphql-casl/src/conditions.ts:59](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L59)

One comparison, flattened out of a condition object.

## Properties

### operator

```ts
readonly operator: LeafOperator;
```

Defined in: [packages/graphql-casl/src/conditions.ts:66](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L66)

The comparison to apply. A bare value is reported as `$eq`.

***

### path

```ts
readonly path: readonly string[];
```

Defined in: [packages/graphql-casl/src/conditions.ts:64](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L64)

The field being compared, already split on `.` — `'author.id'` arrives as
`['author', 'id']`. A single-element path is the common case.

***

### value

```ts
readonly value: unknown;
```

Defined in: [packages/graphql-casl/src/conditions.ts:72](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L72)

The right-hand side, exactly as written on the rule. For `$elemMatch` this
is the nested condition object, un-walked — element matching has no
dialect-independent shape.
