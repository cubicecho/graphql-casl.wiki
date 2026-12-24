# Interface: CreateCanOptions

Defined in: [packages/graphql-casl/src/createCan.ts:35](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L35)

Options for [createCan](../wiki/index.Function.createCan).

## Properties

### onUnconditionedSubject?

```ts
optional onUnconditionedSubject?: UnconditionedSubjectMode;
```

Defined in: [packages/graphql-casl/src/createCan.ts:43](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L43)

How to handle a bare-subject check against a conditioned subject.

#### Default Value

`'warn'`

#### See

[UnconditionedSubjectMode](../wiki/index.Variable.UnconditionedSubjectMode)
