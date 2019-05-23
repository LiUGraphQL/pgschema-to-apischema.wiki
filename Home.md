This wiki defines the exact approach implemented by the [pgschema-to-apischema](https://github.com/LiUGraphQL/pgschema-to-apischema) tool.

You may first want to read an informal [[overview of the approach|Overview-of-the-Approach]].

The approach consists of the following five steps:
1. [[add ID fields|Step-1:-Add-ID-Fields]]
2. [[generate a query type|Step-2:-Generate-Query-Type]]
3. [[add fields to support traversal of edges in the reverse direction|Step-3:-Reverse-Traversal]]
4. [[add fields and types to request edge properties|Step-4:-Edge-Properties]]
5. [[generate a mutation type|Step-5:-Add-Mutation-Type]]