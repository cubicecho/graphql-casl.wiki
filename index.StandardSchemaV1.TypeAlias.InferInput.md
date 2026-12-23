# Type Alias: InferInput\<Schema\>

```ts
type InferInput<Schema> = NonNullable<Schema["~standard"]["types"]>["input"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:85](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/validateArgs.ts#L85)

Infers the input type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
