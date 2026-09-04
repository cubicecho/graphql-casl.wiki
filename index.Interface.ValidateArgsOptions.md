# Interface: ValidateArgsOptions

Defined in: [packages/graphql-casl/src/validateArgs.ts:134](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L134)

Options for [validateArgs](../wiki/index.Function.validateArgs).

## Properties

### replace?

```ts
optional replace?: boolean;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:145](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L145)

Whether the resolver receives the schema's parsed output in place of the
raw arguments. Defaults to `true`, which is the point of a Standard Schema
— defaults, coercion and transforms reach the resolver.

`false` validates only: the arguments the resolver sees are exactly the
ones GraphQL coerced, and the schema's output is discarded. Use it when a
schema's transforms are for checking rather than for shaping, or when a
generated resolver must see its arguments untouched.
