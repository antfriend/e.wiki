## Folksonomy
### is a rapid taxonomy builder
rdf-style statements in the form [subject][predicate][object] can be entered using either a Command Line Interface (CLI) or web api POSTs.
statement examples:
  "guava _isa donut",
  "donut _isa holey thing",
  "robots _love donuts",
  "donuts _is_plural_for donut"

predicates begin with an underscore "_" and end with a space.  Subjects and objects are whatever is on either side of a predicate.

The taxonomy is available, as you build it, via JSON and (coming soon) JSON-LD endpoints of the web api.

