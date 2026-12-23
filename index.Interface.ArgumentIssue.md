# Interface: ArgumentIssue

Defined in: [packages/graphql-casl/src/validateArgs.ts:107](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/validateArgs.ts#L107)

One validation problem, as reported under `extensions.issues` of the error
[validateArgs](../wiki/index.Function.validateArgs) throws. The spec's issue with its path flattened to the
keys alone, so it serializes cleanly.

## Properties

### message

```ts
readonly message: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:109](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/validateArgs.ts#L109)

The validator's message for this problem.

***

### path

```ts
readonly path: readonly (string | number)[];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:114](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/validateArgs.ts#L114)

Where in the arguments it was found, outermost key first — `['input',
'tags', 0]`. Empty for a problem with the arguments as a whole.
