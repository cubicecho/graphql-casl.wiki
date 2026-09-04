# Interface: CreateCanOptions

Defined in: [packages/graphql-casl/src/createCan.ts:38](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/createCan.ts#L38)

Options for [createCan](../wiki/index.Function.createCan).

## Properties

### onUnconditionedSubject?

```ts
optional onUnconditionedSubject?: UnconditionedSubjectMode;
```

Defined in: [packages/graphql-casl/src/createCan.ts:45](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/createCan.ts#L45)

How to handle a bare-subject check against a conditioned subject.
Default `'warn'`.

#### See

[UnconditionedSubjectMode](../wiki/index.TypeAlias.UnconditionedSubjectMode)
