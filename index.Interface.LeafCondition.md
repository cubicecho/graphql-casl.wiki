# Interface: LeafCondition

Defined in: [packages/graphql-casl/src/conditions.ts:56](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/conditions.ts#L56)

One comparison, flattened out of a condition object.

## Properties

### operator

```ts
readonly operator: LeafOperator;
```

Defined in: [packages/graphql-casl/src/conditions.ts:63](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/conditions.ts#L63)

The comparison to apply. A bare value is reported as `$eq`.

***

### path

```ts
readonly path: readonly string[];
```

Defined in: [packages/graphql-casl/src/conditions.ts:61](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/conditions.ts#L61)

The field being compared, already split on `.` — `'author.id'` arrives as
`['author', 'id']`. A single-element path is the common case.

***

### value

```ts
readonly value: unknown;
```

Defined in: [packages/graphql-casl/src/conditions.ts:69](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/conditions.ts#L69)

The right-hand side, exactly as written on the rule. For `$elemMatch` this
is the nested condition object, un-walked — element matching has no
dialect-independent shape.
