# Type Alias: InferInput\<Schema\>

```ts
type InferInput<Schema> = NonNullable<Schema["~standard"]["types"]>["input"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:83](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/validateArgs.ts#L83)

Infers the input type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
