# Type Alias: AppAbility

```ts
type AppAbility = MongoAbility<[Action, any]>;
```

Defined in: [ability.ts:34](https://github.com/vantreeseba/graphql-casl/blob/34c51b09f63beada4ec6c0e55a42a64b5a330830/src/ability.ts#L34)

The ability shape used throughout the middleware.

Uses `MongoAbility<[Action, any]>` because `__typename`-based runtime subject
detection cannot provide static condition typing without CASL's `ForcedSubject`.
