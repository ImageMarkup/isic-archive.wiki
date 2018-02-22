An **annotation** stores a [[user|User]]'s clinical interpretation of a single [[image|Image]], within the context of a given [[study|Study]].

Each **annotation** has the following properties:
* `image`: The [[image|Image]] that this annotation was performed on.
* `user`: The logged-in [[user|User]] who performed this annotation.
* `study`: The [[study|Study]] under which this annotation took place; this defines which **feature**s were available for the user to annotate.
* `startTime`: The UTC time that the `user` started the annotation process.
* `stopTime`: The UTC time that the `user` finished the annotation process.
* `responses`: A list of [[response|Annotation#Response]] items.
* `markups`: A list of [[markup|Markup]] items.

## Response
...

## Markup
...