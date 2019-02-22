This is a walk through of the example at https://github.com/MichaelJCompton/GraphSchemaTools/tree/master/GraphSchema.Examples/AuthorPosts.

It's a simple GraphQL schema modelling an app that allows users to have an account, ad posts and like other posts.  You can check out the schema file [here](https://github.com/MichaelJCompton/GraphSchemaTools/blob/master/GraphSchema.Examples/AuthorPosts/AuthorPosts.graphql)

Because the `AuthorPosts.graphql` GraphQL schema follows the [[Schema Conventions]], GraphSchema can run a GraphQL API for the schema on top of a Dgraph database.

1) Get the GraphSchema GraphQL API up and running - [[Running GraphSchema]]
2) Run GraphQL queries and mutations with the API - [[Example Mutations and Queries]]
