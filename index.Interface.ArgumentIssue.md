# Interface: ArgumentIssue

Defined in: [packages/graphql-casl/src/validateArgs.ts:95](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L95)

One validation problem, as listed under `extensions.issues` of the error [validateArgs](../wiki/index.Function.validateArgs) throws.

## Properties

### message

```ts
readonly message: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:97](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L97)

The validator's message for this problem.

***

### path

```ts
readonly path: readonly (string | number)[];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:102](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L102)

Where in the arguments it was found, outermost key first: `['input', 'tags', 0]`. Empty for a
problem with the arguments as a whole.
