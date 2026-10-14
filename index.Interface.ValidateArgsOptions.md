# Interface: ValidateArgsOptions

Defined in: [packages/graphql-casl/src/validateArgs.ts:132](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L132)

Options for [validateArgs](../wiki/index.Function.validateArgs).

## Properties

### replace?

```ts
optional replace?: boolean;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:146](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L146)

Whether the resolver receives the schema's parsed output in place of the
raw arguments.

#### Remarks

Defaults to `true`, which is the point of a Standard Schema — defaults,
coercion and transforms reach the resolver.

`false` validates only: the arguments the resolver sees are exactly the
ones GraphQL coerced, and the schema's output is discarded. Use it when a
schema's transforms are for checking rather than for shaping, or when a
generated resolver must see its arguments untouched.
