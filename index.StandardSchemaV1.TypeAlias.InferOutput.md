# Type Alias: InferOutput\<Schema\>

```ts
type InferOutput<Schema> = NonNullable<Schema["~standard"]["types"]>["output"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:88](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L88)

Infers the output type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
