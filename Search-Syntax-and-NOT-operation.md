# Search Syntax

The search syntax tweak allows you to enter searches from the dash or the /search page using common boolean operators.

For example
`lesbian AND strapon`
will return all posts containing both "lesbian" and "strapon".

## Technical
This doesn't change anything server side, but translates the boolean operators to BDSMLR's syntax.

# NOT Operator Fix

Currently, the NOT operator is broken server-side. This fix executes the query as written, then filters the returned results to hide the 
terms that should be excluded. As a result, all posts may end up hidden if they all contain the blocked term, but there may be more results on subsequent pages. This is a two-step process, involving both client and server filtering. JKit is limited by what the server returns.

## Example
`strapon NOT pegging`
will execute the search `strapon, "pegging"` and send that to the server. The server, due to a bug, returns `strapon, pegging`. JKit will take the results, scan the tags, and hide any posts tagged with `pegging`.

Planned: v0.3

