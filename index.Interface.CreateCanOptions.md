# Interface: CreateCanOptions

Defined in: [packages/graphql-casl/src/createCan.ts:43](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/createCan.ts#L43)

Options for [createCan](../wiki/index.Function.createCan).

## Properties

### onUnconditionedSubject?

```ts
optional onUnconditionedSubject?: UnconditionedSubjectMode;
```

Defined in: [packages/graphql-casl/src/createCan.ts:50](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/createCan.ts#L50)

How to handle a bare-subject check against a conditioned subject.
Default `'warn'`.

#### See

[UnconditionedSubjectMode](../wiki/index.Variable.UnconditionedSubjectMode)
