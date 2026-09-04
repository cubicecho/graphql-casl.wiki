# Interface: CreateCanOptions

Defined in: [packages/graphql-casl/src/createCan.ts:38](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/createCan.ts#L38)

Options for [createCan](../wiki/index.Function.createCan).

## Properties

### onUnconditionedSubject?

```ts
optional onUnconditionedSubject?: UnconditionedSubjectMode;
```

Defined in: [packages/graphql-casl/src/createCan.ts:45](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/createCan.ts#L45)

How to handle a bare-subject check against a conditioned subject.
Default `'warn'`.

#### See

[UnconditionedSubjectMode](../wiki/index.TypeAlias.UnconditionedSubjectMode)
