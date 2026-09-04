# Interface: Issue

Defined in: [packages/graphql-casl/src/validateArgs.ts:61](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/validateArgs.ts#L61)

The issue interface of the failure output.

## Properties

### message

```ts
readonly message: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:63](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/validateArgs.ts#L63)

The error message of the issue.

***

### path?

```ts
readonly optional path?: readonly (
  | PropertyKey
  | PathSegment)[];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:65](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/validateArgs.ts#L65)

The path of the issue, if any.
