
# GraphQL

Common GraphQL endpoints:

```
/graphql
/api
/api/graphql
/graphql/api
/graphql/graphql
/graphql/v1
/api/v1
/api/graphql/v1
/graphql/api/v1
/graphql/graphql/v1
```

### Universal Query

If you send `query{__typename}` to any GraphQL endpoint, it will include the string `{"data": {"__typename": "query"}}` somewhere in its response. This is known as a universal query, and is a useful tool in probing whether a URL corresponds to a GraphQL service.
- Every GraphQL endpoint has a reserved field called `__typename` that returns the queried object's type as a string.
- GraphQL services will often respond to any non-GraphQL request with a "query not present" or other similar errors
### Enumerate endpoint accepted methods
Generally, GraphQL endpoint accept POST requests with `application/json` content-type.
However, some endpoints may accept alternative methods, such as GET requests or POST requests that use a content-type of `x-www-form-urlencoded`.

- To enumerate other accepted methods, try resending the universal query using alternative HTTP methods.

### Introspection

Introspection is a built-in GraphQL function that enables you to query a server for information about the schema.

It is best practice for introspection to be disabled in production environments, but this advice is not always followed. Following the GraphQL query to probe if introspection is enabled: `{ "query": "{__schema{queryType{name}}}" }`

If introspection is enabled, run the following query to return full details on queries, mutations, subscriptions, types and fragments:

```
 #Full introspection query

    query IntrospectionQuery {
        __schema {
            queryType {
                name
            }
            mutationType {
                name
            }
            subscriptionType {
                name
            }
            types {
             ...FullType
            }
            directives {
                name
                description
                args {
                    ...InputValue
            }
            onOperation  #Often needs to be deleted to run query
            onFragment   #Often needs to be deleted to run query
            onField      #Often needs to be deleted to run query
            }
        }
    }

    fragment FullType on __Type {
        kind
        name
        description
        fields(includeDeprecated: true) {
            name
            description
            args {
                ...InputValue
            }
            type {
                ...TypeRef
            }
            isDeprecated
            deprecationReason
        }
        inputFields {
            ...InputValue
        }
        interfaces {
            ...TypeRef
        }
        enumValues(includeDeprecated: true) {
            name
            description
            isDeprecated
            deprecationReason
        }
        possibleTypes {
            ...TypeRef
        }
    }

    fragment InputValue on __InputValue {
        name
        description
        type {
            ...TypeRef
        }
        defaultValue
    }

    fragment TypeRef on __Type {
        kind
        name
        ofType {
            kind
            name
            ofType {
                kind
                name
                ofType {
                    kind
                    name
                }
            }
        }
    }
```

**Note**: If introspection is enabled but the above query doesn't run, try removing the `onOperation`, `onFragment`, and `onField` directives from the query structure.

If introspection is protected by regex-based control such as blocking the query if matches `__schema{`, it can be bypassed by adding a new line after `__schema`.
Another possible bypass is to try changing method from `POST` to `GET` or change the content-type from `application/json` to `x-www-form-urlencoded`.
**Try also combining both the bypasses.**


If introspection is disabled, take a look at [Clairovoyance](https://github.com/nikitastupin/clairvoyance). Clairvoyance helps to obtain GraphQL API schema even if the introspection is disabled using **suggestions** (when enabled, suggestions return messages such as "There is no entry for 'productInfo'. Did you mean 'productInformation' instead?" that can help mapping the schema even though the introspection is disabled).

### Rate limit bypass

It's possible to use aliases to return multiple instances of the same type of object in one request.
Many endpoints will have some sort of rate limiter in place to prevent brute force attacks. Some rate limiters work based on the number of HTTP requests received rather than the number of operations performed on the endpoint. Because **aliases effectively enable you to send multiple queries in a single HTTP message**, they can bypass this restriction.