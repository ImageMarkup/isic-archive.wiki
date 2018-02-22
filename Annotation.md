# Concepts
An **annotation** stores a [[user|User]]'s clinical interpretation of a single [[image|Image]], within the context of a given [[study|Study]].

Each **annotation** has the following properties:
* `_id`: A unique identifier for this annotation.
* `image`: The [[image|Image]] that this annotation was performed on.
* `user`: The logged-in [[user|User]] who performed this annotation.
* `study`: The [[study|Study]] under which this annotation took place; this defines which **feature**s were available for the user to annotate.
* `startTime`: The UTC time that the `user` started the annotation process.
* `stopTime`: The UTC time that the `user` finished the annotation process.
* `responses`: A list of [[response|Annotation#response]] items, created during this annotation.
* `markups`: A list of [[markup|Annotation#markup]] items, created during this annotation.

## Response
A **response** is a [[user|User]]'s answer to a single [[question|Study#question]], within the context of a given **annotation**. Since [[question|Study#question]]s concern attributes of the entire image, a **response** non-localized (global; lesion-level), and is typically textual.

Depending on the properties of the corresponding [[question|Study#question]], a **response**'s may be entered as free-text or as an enumerated text value. At present, a **response** will always be encoded as a text string, but this may be generalized in the future.

## Markup
...


# Example object
An **annotation** object may look like:
```
{
    "_id": "5a8e42c0120cd619c5c1eb81",
    "image": {
        "_id": "5a8e42bf5db34f881b9a9435",
        "name" "ISIC_0004321"
    },
    "user": {
        "_id": "5a8e42bedf9113f4204fe515",
        "name" "ISIC_0004321"
    },
    "study": {
        "_id": "5a8e42c0b12c4db6763689ec",
        "name" "ISIC_0004321"
    },
    "startTime": "2018-01-24T22:43:12+00:00", 
    "stopTime": "2018-01-24T22:49:37+00:00",
    "responses": [
        "Classify this lesion as benign or malignant": "Benign",
        "Enter any other clinical observations": "atypical nevus"
    ],
    "markups": [
        "Dots : Regular": true,
        "Structureless : Homogeneous pattern : NOS": false
    ]
}
```