# Search Syntax

_This page describes a feature planned for a future release of BDSMLR. These features are targeted to the v0.3 release._

The search syntax tweak allows you to enter searches from the dash or the /search page using common boolean operators.

For example
`lesbian AND strapon`
will return all posts containing both "lesbian" and "strapon".

Supported operators are
* AND -- requires a match to have the terms on both sides of the AND
* OR -- requires a post to have either term on both sides of the OR
* NOT -- blocks posts that include the tag.

Attempting to compose a compounded NOT statement is invalid. i.e. `NOT foo OR bar` is the same as `bar NOT foo`, not `NOT (foo OR bar)`

C-style operators may also be used -- &&, ||, and !
Google-style NOT is also supported. 

`lesbian && wlw && strapon !bondage -lezdom` is a valid query. In BDSMLR syntax, this is `'lesbian, wlw, strapon', "bondage, lezdom"`, but more sensible.

### Technical
This doesn't change anything server side, but translates the operators to BDSMLR's syntax.

# NOT Operator Fix

Currently, the NOT operator is broken server-side. This fix executes the query as written, then filters the returned results to hide the 
terms that should be excluded. As a result, all posts may end up hidden if they all contain the blocked term, but there may be more results on subsequent pages. This is a two-step process, involving both client and server filtering. JKit is limited by what the server returns.

## Example
`strapon NOT pegging`
will execute the search `strapon, "pegging"` and send that to the server. The server, due to a bug, returns `strapon, pegging`. JKit will take the results, scan the tags, and hide any posts tagged with `pegging`.

## Future
Currently, the bug with the NOT operation means those tags will be returned, because JKit parses the new URL string for the not operator. A future enhancement will use local storage to track the NOT, and not pass it to bdsmlr if the NOT fix is enabled. This will results in fewer incorrect results being returned, and more overall results per page.

# Exclusions
The sensible search syntax and NOT fix only apply to the global, site-wide search. Local blog searches (blog.bdsmlr.com/search) cannot use the sensible syntax.

Planned: v0.3

