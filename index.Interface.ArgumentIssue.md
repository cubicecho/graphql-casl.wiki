# Interface: ArgumentIssue

Defined in: [packages/graphql-casl/src/validateArgs.ts:109](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L109)

One validation problem, as reported under `extensions.issues` of the error
[validateArgs](../wiki/index.Function.validateArgs) throws. The spec's issue with its path flattened to the
keys alone, so it serializes cleanly.

## Properties

### message

```ts
readonly message: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:111](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L111)

The validator's message for this problem.

***

### path

```ts
readonly path: readonly (string | number)[];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:116](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/validateArgs.ts#L116)

Where in the arguments it was found, outermost key first — `['input',
'tags', 0]`. Empty for a problem with the arguments as a whole.
