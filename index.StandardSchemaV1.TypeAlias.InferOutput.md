# Type Alias: InferOutput\<Schema\>

```ts
type InferOutput<Schema> = NonNullable<Schema["~standard"]["types"]>["output"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:88](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/validateArgs.ts#L88)

Infers the output type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
