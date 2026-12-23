# Type Alias: AbilityLike

```ts
type AbilityLike = {
  can: boolean;
};
```

Defined in: [packages/graphql-casl/src/ability.ts:55](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/ability.ts#L55)

Minimal structural type for anything with a CASL-style `can` method — what
the rule layer needs to check an action against a subject.

## Remarks

A typed [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility) satisfies it; the method shape keeps
type-checking for consumers who annotate their ability with this type, unlike
a `(...args: any[])` shim.

The optional third argument is CASL's field-level check
(`can('read', user, 'email')`), which `createCan(...).fields` uses to decide a
whole type's fields from the ability alone.

## Methods

### can()

```ts
can(
   action, 
   subject, 
   field?): boolean;
```

Defined in: [packages/graphql-casl/src/ability.ts:57](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/ability.ts#L57)

#### Parameters

##### action

[`Action`](../wiki/index.TypeAlias.Action)

##### subject

`any`

##### field?

`string`

#### Returns

`boolean`
