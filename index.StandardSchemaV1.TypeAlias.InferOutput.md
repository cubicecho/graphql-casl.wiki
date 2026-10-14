# Type Alias: InferOutput\<Schema\>

```ts
type InferOutput<Schema> = NonNullable<Schema["~standard"]["types"]>["output"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:88](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L88)

Infers the output type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
