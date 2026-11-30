# Type Alias: InferOutput\<Schema\>

```ts
type InferOutput<Schema> = NonNullable<Schema["~standard"]["types"]>["output"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:88](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/validateArgs.ts#L88)

Infers the output type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
