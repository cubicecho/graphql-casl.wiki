# Type Alias: AppAbility

```ts
type AppAbility = MongoAbility<[Action, any]>;
```

Defined in: [ability.ts:34](https://github.com/vantreeseba/graphql-casl/blob/7d92ab7c83fb0ebd1f22b7beec537d11865944d6/src/ability.ts#L34)

The ability shape used throughout the middleware.

Uses `MongoAbility<[Action, any]>` because `__typename`-based runtime subject
detection cannot provide static condition typing without CASL's `ForcedSubject`.
