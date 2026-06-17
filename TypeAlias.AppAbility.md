# Type Alias: AppAbility

```ts
type AppAbility = MongoAbility<[Action, any]>;
```

Defined in: [ability.ts:34](https://github.com/vantreeseba/graphql-casl/blob/ad3092198c1a38d0afdeda0658a49f92579fa812/src/ability.ts#L34)

The ability shape used throughout the middleware.

Uses `MongoAbility<[Action, any]>` because `__typename`-based runtime subject
detection cannot provide static condition typing without CASL's `ForcedSubject`.
