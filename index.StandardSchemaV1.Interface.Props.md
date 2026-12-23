# Interface: Props\<Input, Output\>

Defined in: [packages/graphql-casl/src/validateArgs.ts:30](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L30)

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

Defined in: [packages/graphql-casl/src/validateArgs.ts:38](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L38)

Inferred types associated with the schema.

***

### validate

```ts
readonly validate: (value) => 
  | Result<Output>
| Promise<Result<Output>>;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:36](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L36)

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

Defined in: [packages/graphql-casl/src/validateArgs.ts:34](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L34)

The vendor name of the schema library.

***

### version

```ts
readonly version: 1;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:32](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L32)

The version number of the standard.
