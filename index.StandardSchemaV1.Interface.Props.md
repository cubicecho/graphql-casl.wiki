# Interface: Props\<Input, Output\>

Defined in: [packages/graphql-casl/src/validateArgs.ts:34](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L34)

The Standard Schema properties interface.

## Type Parameters

### Input

`Input` = `unknown`

### Output

`Output` = `Input`

## Properties

### types?

```ts
readonly optional types?: Types<Input, Output>;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:42](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L42)

Inferred types associated with the schema.

***

### validate

```ts
readonly validate: (value) => 
  | Result<Output>
| Promise<Result<Output>>;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:40](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L40)

Validates unknown input values.

#### Parameters

##### value

`unknown`

#### Returns

  \| [`Result`](../wiki/index.StandardSchemaV1.TypeAlias.Result)\<`Output`\>
  \| `Promise`\<[`Result`](../wiki/index.StandardSchemaV1.TypeAlias.Result)\<`Output`\>\>

***

### vendor

```ts
readonly vendor: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:38](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L38)

The vendor name of the schema library.

***

### version

```ts
readonly version: 1;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:36](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L36)

The version number of the standard.
