# Interface: Issue

Defined in: [packages/graphql-casl/src/validateArgs.ts:63](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/validateArgs.ts#L63)

The issue interface of the failure output.

## Properties

### message

```ts
readonly message: string;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:65](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/validateArgs.ts#L65)

The error message of the issue.

***

### path?

```ts
readonly optional path?: readonly (
  | PropertyKey
  | PathSegment)[];
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:67](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/validateArgs.ts#L67)

The path of the issue, if any.
