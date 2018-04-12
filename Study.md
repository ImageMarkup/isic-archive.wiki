# Concept
A **study** gathers clinical interpretations on a set of [[image|Image]]s from a set of [[user|User]]s.

The prompts for clinical interpretation may in the form of **question**s or **feature**s.

Each **study** has the following properties:
* `_id`: The unique identifier for this study.
* `name`: The human-readable name for this study.
* `description`: The paragraph-length description of this study.
* `images`: The list of [[image|Image]] items, each of which will be annotated for this study.
* `users`: The list of **annotator** [[user|User]] items, each of whom will create annotations for this study.
* `questions`: The list **question**s that are posed to annotators during this study.
* `features`: The list of **feature**s that are available for annotators to markup.
* `creator`: The [[user|User]] who created this study.
* `created`: The UTC time that the study was created.

## Question
...

## Feature
A **feature** is a type of clinically-observable localized visual pattern within the skin.

**Features** are not clinical properties of an entire lesion (e.g. lesion symmetry); **features** must occur at specific locations within the skin. **Features** are also not particular observed instances of a pattern within an image: that is **[[markup|Annotation#markup]]**; **features** are a prototypical kinds of patterns.

At present, only **features** from the *Master Feature List* may be included in a **study**. When so included, **study** **annotators** will prompted to search for all included **features** in each **image** of the **study**, creating **[[markup|Annotation#markup]]** as a result.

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