# Function: validateGraphQLRules()

```ts
function validateGraphQLRules(
   schema, 
   rules, 
   options?): void;
```

Defined in: [packages/graphql-casl/src/validateGraphQLRules.ts:134](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateGraphQLRules.ts#L134)

Checks stored [GraphQLRule](../wiki/index.TypeAlias.GraphQLRule)s against a schema.

## Parameters

### schema

`GraphQLSchema`

The schema the rules are checked against.

### rules

readonly `unknown`[]

The stored rules, as loaded.

### options?

[`ValidateGraphQLRulesOptions`](../wiki/index.Interface.ValidateGraphQLRulesOptions)

The [ValidateGraphQLRulesOptions](../wiki/index.Interface.ValidateGraphQLRulesOptions).

## Returns

`void`

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) If any rule could not do what it says; it lists *every* problem.

## Remarks

Per rule it checks the shape, the action, the subject, the `fields`, and the operators and field names
in `conditions`. Condition *values* are not checked. Call it where the rules are loaded, and in a test.

## Example

```ts
const rules: GraphQLRule<AppSubjectMap>[] = await db.loadPermissionRules();
validateGraphQLRules(schema, rules); // throws PermissionsError on drift
const ability = buildGraphQLAbility<AppSubjectMap>(rules);
```
