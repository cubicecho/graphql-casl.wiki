# Variable: abilityOptions

```ts
const abilityOptions: {
  detectSubjectType: (obj) => string;
};
```

Defined in: [ability.ts:47](https://github.com/vantreeseba/graphql-casl/blob/7418b40ee50342f0237dcfeb29e3254fd423a673/src/ability.ts#L47)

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
