# Interface: Issue

Defined in: [packages/graphql-casl/src/validateArgs.ts:59](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/validateArgs.ts#L59)

The issue interface of the failure output.

## Properties

### message

```ts
readonly message: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:61](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/validateArgs.ts#L61)

The error message of the issue.

***

### path?

```ts
readonly optional path?: readonly (
  | PropertyKey
  | PathSegment)[];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:63](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/validateArgs.ts#L63)

The path of the issue, if any.
