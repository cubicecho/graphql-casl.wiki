# Interface: CreateCanOptions

Defined in: [packages/graphql-casl/src/createCan.ts:43](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/createCan.ts#L43)

Options for [createCan](../wiki/index.Function.createCan).

## Properties

### onUnconditionedSubject?

```ts
optional onUnconditionedSubject?: UnconditionedSubjectMode;
```

Defined in: [packages/graphql-casl/src/createCan.ts:50](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/createCan.ts#L50)

How to handle a bare-subject check against a conditioned subject.
Default `'warn'`.

#### See

[UnconditionedSubjectMode](../wiki/index.Variable.UnconditionedSubjectMode)
