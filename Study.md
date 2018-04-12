# Concept
A **study** gathers clinical interpretations on a set of [[image|Image]]s from a set of [[user|User]]s.

The prompts for clinical interpretation may in the form of **question**s or **feature**s.

Each **study** has the following properties:
* `_id`: The unique identifier for this study.
* `name`: The human-readable name for this study.
* `description`: The paragraph-length description of this study.
* `images`: The list of [[image|Image]] items, each of which will be annotated for this study.
* `users`: The list of [[user|User]] items, each of whom will create annotations for this study.
* `questions`: The list **question**s that are posed to annotators during this study.
* `features`: The list of **feature**s that are available for annotators to markup.
* `creator`: The [[user|User]] who created this study.
* `created`: The UTC time that the study was created.

## Question
...

## Feature
A **feature** is a type of clinically-observable localized visual pattern within the skin.

**Features** are not clinical properties of an entire lesion (e.g. lesion symmetry); they must occur at specific locations within the skin. **Features** are also not particular instances of a pattern within an image: that is **[[*markup*|Annotation#markup]]**.

At present, only **features** from the "Master Feature List" 


### Master Feature List



# Example
A typical **study** object is JSON-encoded, and may look like:
```
{
    "_id": "",
    ...
}
```
...

# API
...