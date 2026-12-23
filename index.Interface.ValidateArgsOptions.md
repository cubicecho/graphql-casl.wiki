# Interface: ValidateArgsOptions

Defined in: [packages/graphql-casl/src/validateArgs.ts:119](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L119)

Options for [validateArgs](../wiki/index.Function.validateArgs).

## Properties

### replace?

```ts
optional replace?: boolean;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:128](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L128)

Whether the resolver receives the schema's parsed output in place of the raw arguments.

#### Default Value

`true`

#### Remarks

`false` validates only: the resolver sees the arguments GraphQL coerced, and the output is discarded.
