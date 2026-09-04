# Type Alias: InferInput\<Schema\>

```ts
type InferInput<Schema> = NonNullable<Schema["~standard"]["types"]>["input"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:83](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L83)

Infers the input type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
