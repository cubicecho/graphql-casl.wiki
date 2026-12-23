# apollo

The Apollo Server integration, `@vantreeseba/graphql-casl/apollo`: reports filtered denials into the
finished response.

## Remarks

The schema is still guarded with `applyPermissions`, which never sees the response. The plugin is
typed against the slice of Apollo Server's plugin contract it uses, which versions 4 and 5 share, so
`@apollo/server` is not a dependency.

## Example

```ts
import { ApolloServer } from '@apollo/server';
import { applyPermissions } from '@vantreeseba/graphql-casl';
import { reportDenialsPlugin } from '@vantreeseba/graphql-casl/apollo';

const server = new ApolloServer<Context>({
  schema: applyPermissions<Resolvers>(schema, permissions, { onDeny: 'filter' }),
  plugins: [reportDenialsPlugin()],
});
```

## Interfaces

- [ReportDenialsApolloPlugin](../wiki/apollo.Interface.ReportDenialsApolloPlugin)

## Type Aliases

- [ApolloResponseBody](../wiki/apollo.TypeAlias.ApolloResponseBody)

## Functions

- [reportDenialsPlugin](../wiki/apollo.Function.reportDenialsPlugin)
