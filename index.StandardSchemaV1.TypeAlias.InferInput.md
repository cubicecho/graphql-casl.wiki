# Type Alias: InferInput\<Schema\>

```ts
type InferInput<Schema> = NonNullable<Schema["~standard"]["types"]>["input"];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:85](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L85)

Infers the input type of a Standard Schema.

## Type Parameters

### Schema

`Schema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)
