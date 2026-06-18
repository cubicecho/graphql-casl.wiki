# Variable: abilityOptions

```ts
const abilityOptions: {
  detectSubjectType: (obj) => string;
};
```

Defined in: [ability.ts:47](https://github.com/vantreeseba/graphql-casl/blob/9516676a12fa4b5e9757f518dc6a2965e4a09585/src/ability.ts#L47)

CASL options to pass to `createMongoAbility` / `AbilityBuilder.build`.

`detectSubjectType` reads `__typename`, so subjects tagged by `createTyped`
are resolved at runtime without CASL's `ForcedSubject`.

## Type Declaration

### detectSubjectType

```ts
detectSubjectType: (obj) => string;
```

#### Parameters

##### obj

`Record`\<`PropertyKey`, `unknown`\>

#### Returns

`string`
