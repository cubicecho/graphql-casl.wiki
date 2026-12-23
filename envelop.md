# envelop

The [envelop](https://the-guild.dev/graphql/envelop) integration,
`@vantreeseba/graphql-casl/envelop`: enforces a permissions map without wrapping the schema.

## Remarks

[useGraphQLCasl](../wiki/envelop.Function.useGraphQLCasl) calls [resolvePermissions](../wiki/index.Function.resolvePermissions), so the map and its options mean what they mean
under `applyPermissions`, except on a subscription field. The plugin guards that field's `resolve` and
never its `subscribe`, so a denied caller still starts the source stream and is refused on each event.
`@envelop/core` and `@envelop/on-resolve` are optional peer dependencies that only this entry needs.

## Example

```ts
import { createYoga } from 'graphql-yoga';
import { useGraphQLCasl } from '@vantreeseba/graphql-casl/envelop';

const yoga = createYoga({
  schema,
  plugins: [useGraphQLCasl<Resolvers>({ permissions, fallbackRule: deny })],
});
```

## Interfaces

- [GraphQLCaslPluginOptions](../wiki/envelop.Interface.GraphQLCaslPluginOptions)

## Functions

- [useGraphQLCasl](../wiki/envelop.Function.useGraphQLCasl)
