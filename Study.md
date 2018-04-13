# Concept
A **study** gathers clinical interpretations on a set of [[image|Image]]s from a set of [[user|User]]s.

The prompts for clinical interpretation may in the form of **questions** or **features**.

Each **study** has the following properties:
* `_id`: A unique identifier
* `name`: A human-readable name
* `description`: A paragraph-length description
* `images`: A list of **[[images|Image]]**, each of which will be annotated
* `users`: A list of participating **[[annotators|Study#annotator]]**
* `questions`: A list **questions** that are posed to **annotators**
* `features`: A list of **features** that are available for **annotators** to markup
* `creator`: A **[[user|User]]** who created this **study**
* `created`: A [UTC time](https://en.wikipedia.org/wiki/Coordinated_Universal_Time]) when this was created

## Annotator
An **annotator** is a **[[user|User]]** who is participating in a **study**. All **annotators** are treated equally, so every **image**, **question**, and **feature** within the **study** is presented to every **annotator**.

## Question
A **question** is textual prompt, asking for clinical interpretations regarding a whole **image**.

For each **question** in a **study**, **annotators** will prompted input a free-text value or a multiple-choice text value (depending on the properties of the **question**) on each **image** of the **study**, creating **[[responses|Annotation#response]]** in an **[[annotation|Annotation]]** as a result.


## Feature
A **feature** is a type of clinically-observable localized visual pattern within the skin.

**Features** are not clinical properties of an entire lesion (e.g. lesion symmetry); rather, **features** must occur at specific locations within the skin. **Features** are also not particular observed instances of a pattern within an image: that is **[[markup|Annotation#markup]]**; rather, **features** are prototypical kinds of patterns.

When a **feature** is included in a **study**, **annotators** will prompted provide their clinical interpretation of the location of all included **features** in each **image** of the **study**, creating **[[markups|Annotation#markup]]** in an **[[annotation|Annotation]]** as a result.

### Master Feature List
At present, only **features** from the *Master Feature List* may be included in a **study**. The *Master Feature List* consists of:

<details>
  <summary>Click to expand</summary>
  <ul>
    <li><code>Lines : Angulated lines / Polygons / Zig-zag pattern</code></li>
    <li><code>Lines : Atypical pigment network / Reticulation</code></li>
    <li><code>Lines : Branched streaks</code></li>
    <li><code>Lines : Broadened pigment network / Reticulation</code></li>
    <li><code>Lines : Cerebriform pattern</code></li>
    <li><code>Lines : Crypts</code></li>
    <li><code>Lines : Delicate pigment network / Reticulation</code></li>
    <li><code>Lines : Fibrillar pattern</code></li>
    <li><code>Lines : Fingerprint pattern</code></li>
    <li><code>Lines : Leaf like areas</code></li>
    <li><code>Lines : Negative pigment network</code></li>
    <li><code>Lines : Parallel furrows pattern (volar lesions)</code></li>
    <li><code>Lines : Parallel lines (volar lesions)</code></li>
    <li><code>Lines : Parallel ridge pattern (volar lesions)</code></li>
    <li><code>Lines : Pseudopods</code></li>
    <li><code>Lines : Radial streaming</code></li>
    <li><code>Lines : Rhomboids (facial skin)</code></li>
    <li><code>Lines : Shiny white streaks</code></li>
    <li><code>Lines : Spoke wheel areas</code></li>
    <li><code>Lines : Streaks</code></li>
    <li><code>Lines : Starburst pattern</code></li>
    <li><code>Lines : Typical pigment network / Reticulation</code></li>
    <li><code>Lines : NOS</code></li>
    <li><code>Globules / Clods : Blue</code></li>
    <li><code>Globules / Clods : Blue-gray ovoid nests</code></li>
    <li><code>Globules / Clods : Cobblestone pattern</code></li>
    <li><code>Globules / Clods : Comedo-like openings</code></li>
    <li><code>Globules / Clods : Concentric</code></li>
    <li><code>Globules / Clods : Irregular</code></li>
    <li><code>Globules / Clods : Regular</code></li>
    <li><code>Globules / Clods : Leaflike area</code></li>
    <li><code>Globules / Clods : Spoke wheel areas</code></li>
    <li><code>Globules / Clods : Milia-like cysts</code></li>
    <li><code>Globules / Clods : Milky red</code></li>
    <li><code>Globules / Clods : Lacunae : Red</code></li>
    <li><code>Globules / Clods : Lacunae : Black</code></li>
    <li><code>Globules / Clods : Lacunae : Blue</code></li>
    <li><code>Globules / Clods : Lacunae : Red-purple</code></li>
    <li><code>Globules / Clods : Lacunae : NOS</code></li>
    <li><code>Globules / Clods : Rim of brown globules</code></li>
    <li><code>Globules / Clods : Shiny white blotches and strands</code></li>
    <li><code>Globules / Clods : Variant of spoke wheel area</code></li>
    <li><code>Globules / Clods : White</code></li>
    <li><code>Globules / Clods : NOS</code></li>
    <li><code>Dots : Annular-granular pattern</code></li>
    <li><code>Dots : Black</code></li>
    <li><code>Dots : Blue-gray</code></li>
    <li><code>Dots : Brown</code></li>
    <li><code>Dots : Granularity</code></li>
    <li><code>Dots : Irregular</code></li>
    <li><code>Dots : Linear</code></li>
    <li><code>Dots : Milia-like cysts</code></li>
    <li><code>Dots : Peppering</code></li>
    <li><code>Dots : Regular</code></li>
    <li><code>Dots : Rosettes</code></li>
    <li><code>Dots : Targetoid</code></li>
    <li><code>Dots : Yellow</code></li>
    <li><code>Dots : NOS</code></li>
    <li><code>Circles & Semicircles : Asymmetric follicular openings</code></li>
    <li><code>Circles & Semicircles : Brown</code></li>
    <li><code>Circles & Semicircles : Circle within a circle</code></li>
    <li><code>Circles & Semicircles : Fish scale (mucosal lesions)</code></li>
    <li><code>Circles & Semicircles : Gray</code></li>
    <li><code>Circles & Semicircles : White</code></li>
    <li><code>Circles & Semicircles : NOS</code></li>
    <li><code>Structureless : Blotch irregular</code></li>
    <li><code>Structureless : Blotch regular</code></li>
    <li><code>Structureless : Blue-whitish veil</code></li>
    <li><code>Structureless : Central white patch</code></li>
    <li><code>Structureless : Homogeneous pattern : Blue</code></li>
    <li><code>Structureless : Homogeneous pattern : Brown</code></li>
    <li><code>Structureless : Homogeneous pattern : Pink</code></li>
    <li><code>Structureless : Homogeneous pattern : NOS</code></li>
    <li><code>Structureless : Milky red areas</code></li>
    <li><code>Structureless : Pseudonetwork</code></li>
    <li><code>Structureless : Rainbow pattern</code></li>
    <li><code>Structureless : Scar-like depigmentation</code></li>
    <li><code>Structureless : Strawberry pattern</code></li>
    <li><code>Structureless : Structureless brown (tan)</code></li>
    <li><code>Structureless : NOS</code></li>
    <li><code>Vessels : Arborizing</code></li>
    <li><code>Vessels : Comma</code></li>
    <li><code>Vessels : Corkscrew</code></li>
    <li><code>Vessels : Crown</code></li>
    <li><code>Vessels : Dotted</code></li>
    <li><code>Vessels : Glomerular</code></li>
    <li><code>Vessels : Hairpin</code></li>
    <li><code>Vessels : Linear irregular</code></li>
    <li><code>Vessels : Monomorphous</code></li>
    <li><code>Vessels : Polymorphous</code></li>
    <li><code>Vessels : String of pearls</code></li>
    <li><code>Vessels : Targetoid</code></li>
    <li><code>Vessels : NOS</code></li>
    <li><code>Network : Atypical pigment network / Reticulation</code></li>
    <li><code>Network : Broadened pigment network / Reticulation</code></li>
    <li><code>Network : Delicate Pigment Network / Reticulation</code></li>
    <li><code>Network : Negative pigment network</code></li>
    <li><code>Network : Typical pigment network / Reticulation</code></li>
    <li><code>Network : NOS</code></li>
    <li><code>Pattern : Cerebriform</code></li>
    <li><code>Pattern : Fibrilar</code></li>
    <li><code>Pattern : Fingerprint</code></li>
    <li><code>Pattern : Homogeneous : Blue</code></li>
    <li><code>Pattern : Homogeneous : Brown</code></li>
    <li><code>Pattern : Homogeneous : Pink</code></li>
    <li><code>Pattern : Homogeneous : NOS</code></li>
    <li><code>Pattern : Honeycomb</code></li>
    <li><code>Pattern : Latticelike</code></li>
    <li><code>Pattern : Parallel furrow</code></li>
    <li><code>Pattern : Parallel ridge</code></li>
    <li><code>Pattern : Rainbow</code></li>
    <li><code>Pattern : Starburst</code></li>
    <li><code>Pattern : Strawberry</code></li>
    <li><code>Pattern : NOS</code></li>
    <li><code>Regression structures : Peppering / Granularity</code></li>
    <li><code>Regression structures : Scarlike depigmentation</code></li>
    <li><code>Regression structures : NOS</code></li>
    <li><code>Shiny white structures : Rosettes</code></li>
    <li><code>Shiny white structures : Shiny white blotches and strands</code></li>
    <li><code>Shiny white structures : Shiny white streaks</code></li>
    <li><code>Shiny white structures : NOS</code></li>
    <li><code>Facial Skin : Annular-granular pattern</code></li>
    <li><code>Facial Skin : Asymmetric follicular openings</code></li>
    <li><code>Facial Skin : Brown circles</code></li>
    <li><code>Facial Skin : Circle within a circle</code></li>
    <li><code>Facial Skin : Pseudonetwork</code></li>
    <li><code>Facial Skin : Rhomboids / Zig-zag pattern</code></li>
    <li><code>Volar lesions : Parallel furrow pattern</code></li>
    <li><code>Volar lesions : Fibrilar pattern</code></li>
    <li><code>Volar lesions : Latticelike pattern</code></li>
    <li><code>Volar lesions : Parallel lines</code></li>
    <li><code>Volar lesions : Parallel ridge pattern</code></li>
    <li><code>Nail lesions : Blood spots</code></li>
    <li><code>Nail lesions : Granular inclusions</code></li>
    <li><code>Nail lesions : Hutchinson sign</code></li>
    <li><code>Nail lesions : Irregular lines</code></li>
    <li><code>Nail lesions : Pseudo-Hutchinson sign</code></li>
    <li><code>Nail lesions : Splinter hemorrhage</code></li>
    <li><code>Nail lesions : Regular lines</code></li>
    <li><code>Miscellaneous : Angulated lines / Polygons</code></li>
    <li><code>Miscellaneous : Annular-granular pattern</code></li>
    <li><code>Miscellaneous : Asymmetric pigmented follicular openings</code></li>
    <li><code>Miscellaneous : Blood spots</code></li>
    <li><code>Miscellaneous : Blotch irregular</code></li>
    <li><code>Miscellaneous : Blotch regular</code></li>
    <li><code>Miscellaneous : Blue-whitish veil</code></li>
    <li><code>Miscellaneous : Circle within a circle</code></li>
    <li><code>Miscellaneous : Comedo-like openings</code></li>
    <li><code>Miscellaneous : Crypts</code></li>
    <li><code>Miscellaneous : Disruption of parallelism</code></li>
    <li><code>Miscellaneous : Fissures</code></li>
    <li><code>Miscellaneous : Granularity or granules</code></li>
    <li><code>Miscellaneous : Hutchinson sign</code></li>
    <li><code>Miscellaneous : Lacunae : Red</code></li>
    <li><code>Miscellaneous : Lacunae : Black</code></li>
    <li><code>Miscellaneous : Lacunae : Blue</code></li>
    <li><code>Miscellaneous : Lacunae : Red-purple</code></li>
    <li><code>Miscellaneous : Lacunae : NOS</code></li>
    <li><code>Miscellaneous : Leaflike area</code></li>
    <li><code>Miscellaneous : Milia-like cysts, cloudy or starry</code></li>
    <li><code>Miscellaneous : Moth-eaten border</code></li>
    <li><code>Miscellaneous : Pseudo-Hutchinson sign</code></li>
    <li><code>Miscellaneous : Pseudonetwork</code></li>
    <li><code>Miscellaneous : Pseudopods</code></li>
    <li><code>Miscellaneous : Radial streaming</code></li>
    <li><code>Miscellaneous : Regularly bended ribbon sign</code></li>
    <li><code>Miscellaneous : Rhomboids / Zig-zag pattern</code></li>
    <li><code>Miscellaneous : Ridges</code></li>
    <li><code>Miscellaneous : Scale</code></li>
    <li><code>Miscellaneous : Setting-sun pattern</code></li>
    <li><code>Miscellaneous : Spoke wheel area</code></li>
    <li><code>Miscellaneous : Streaks</code></li>
    <li><code>Miscellaneous : String of pearls</code></li>
    <li><code>Miscellaneous : Structureless, brown (tan)</code></li>
    <li><code>Miscellaneous : Twisted red loops</code></li>
    <li><code>Miscellaneous : Ulceration / Erosion</code></li>
  </ul>
</details>

### Feature Synonyms

Some types of visual patterns appear multiple times on the *Master Feature List* as distinct **features**, as the same semantic pattern may be commonly referred to using multiple terminologies or locations within a hierarchy.

However, to preserve information about which particular **feature** an **annotator** is actually using, the API does not recognize or combine synonymous **feature** terms. Instead, it is the responsibility of the client (either a web application or an API script) to include all synonymous **features** when creating a **study** and when performing queries of **markups**.

For reference, the synonymous terms of the *Master Feature List* are:
<details>
  <summary>Click to expand</summary>
  <table>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Angulated lines / Polygons / Zig-zag pattern</code></li>
          <li><code>Miscellaneous : Angulated lines / Polygons</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Atypical pigment network / Reticulation</code></li>
          <li><code>Network : Atypical pigment network / Reticulation</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Broadened pigment network / Reticulation</code></li>
          <li><code>Network : Broadened pigment network / Reticulation</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Crypts</code></li>
          <li><code>Miscellaneous : Crypts</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Delicate pigment network / Reticulation</code></li>
          <li><code>Network : Delicate Pigment Network / Reticulation</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Negative pigment network</code></li>
          <li><code>Network : Negative pigment network</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Pseudopods</code></li>
          <li><code>Miscellaneous : Pseudopods</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Radial streaming</code></li>
          <li><code>Miscellaneous : Radial streaming</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Spoke wheel areas</code></li>
          <li><code>Globules / Clods : Spoke wheel areas</code></li>
          <li><code>Miscellaneous : Spoke wheel area</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Streaks</code></li>
          <li><code>Miscellaneous : Streaks</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Starburst pattern</code></li>
          <li><code>Pattern : Starburst</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Typical pigment network / Reticulation</code></li>
          <li><code>Network : Typical pigment network / Reticulation</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Comedo-like openings</code></li>
          <li><code>Miscellaneous : Comedo-like openings</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Leaf like areas</code></li>
          <li><code>Globules / Clods : Leaflike area</code></li>
          <li><code>Miscellaneous : Leaflike area</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Milia-like cysts</code></li>
          <li><code>Dots : Milia-like cysts</code></li>
          <li><code>Miscellaneous : Milia-like cysts, cloudy or starry</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Shiny white blotches and strands</code></li>
          <li><code>Shiny white structures : Shiny white blotches and strands</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Dots : Annular-granular pattern</code></li>
          <li><code>Facial Skin : Annular-granular pattern</code></li>
          <li><code>Miscellaneous : Annular-granular pattern</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Dots : Rosettes</code></li>
          <li><code>Shiny white structures : Rosettes</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Circles & Semicircles : Asymmetric follicular openings</code></li>
          <li><code>Facial Skin : Asymmetric follicular openings</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Circles & Semicircles : Circle within a circle</code></li>
          <li><code>Facial Skin : Circle within a circle</code></li>
          <li><code>Miscellaneous : Circle within a circle</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Pseudonetwork</code></li>
          <li><code>Facial Skin : Pseudonetwork</code></li>
          <li><code>Miscellaneous : Pseudonetwork</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Nail lesions : Blood spots</code></li>
          <li><code>Miscellaneous : Blood spots</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Nail lesions : Hutchinson sign</code></li>
          <li><code>Miscellaneous : Hutchinson sign</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Nail lesions : Pseudo-Hutchinson sign</code></li>
          <li><code>Miscellaneous : Pseudo-Hutchinson sign</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Vessels : String of pearls</code></li>
          <li><code>Miscellaneous : String of pearls</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Blotch irregular</code></li>
          <li><code>Miscellaneous : Blotch irregular</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Blotch regular</code></li>
          <li><code>Miscellaneous : Blotch regular</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Blue-whitish veil</code></li>
          <li><code>Miscellaneous : Blue-whitish veil</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Parallel furrows pattern (volar lesions)</code></li>
          <li><code>Pattern : Parallel furrow</code></li>
          <li><code>Volar lesions : Parallel furrow pattern</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Parallel lines (volar lesions)</code></li>
          <li><code>Pattern : Parallel ridge</code></li>
          <li><code>Volar lesions : Parallel lines</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Parallel ridge pattern (volar lesions)</code></li>
          <li><code>Volar lesions : Parallel ridge pattern</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Lacunae : Red</code></li>
          <li><code>Miscellaneous : Lacunae : Red</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Lacunae : Black</code></li>
          <li><code>Miscellaneous : Lacunae : Black</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Lacunae : Blue</code></li>
          <li><code>Miscellaneous : Lacunae : Blue</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Lacunae : Red-purple</code></li>
          <li><code>Miscellaneous : Lacunae : Red-purple</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Globules / Clods : Lacunae : NOS</code></li>
          <li><code>Miscellaneous : Lacunae : NOS</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Fibrillar pattern</code></li>
          <li><code>Pattern : Fibrilar</code></li>
          <li><code>Volar lesions : Fibrilar pattern</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Pattern : Latticelike</code></li>
          <li><code>Volar lesions : Latticelike pattern</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Rainbow pattern</code></li>
          <li><code>Pattern : Rainbow</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Cerebriform pattern</code></li>
          <li><code>Pattern : Cerebriform</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Strawberry pattern</code></li>
          <li><code>Pattern : Strawberry</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Scar-like depigmentation</code></li>
          <li><code>Regression structures : Scarlike depigmentation</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Dots : Peppering</code></li>
          <li><code>Regression structures : Peppering / Granularity</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Shiny white streaks</code></li>
          <li><code>Shiny white structures : Shiny white streaks</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Homogeneous pattern : Blue</code></li>
          <li><code>Pattern : Homogeneous : Blue</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Homogeneous pattern : Brown</code></li>
          <li><code>Pattern : Homogeneous : Brown</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Homogeneous pattern : Pink</code></li>
          <li><code>Pattern : Homogeneous : Pink</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Homogeneous pattern : NOS</code></li>
          <li><code>Pattern : Homogeneous : NOS</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Circles & Semicircles : Brown</code></li>
          <li><code>Facial Skin : Brown circles</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Structureless : Structureless brown (tan)</code></li>
          <li><code>Miscellaneous : Structureless, brown (tan)</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Fingerprint pattern</code></li>
          <li><code>Pattern : Fingerprint</code></li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><code>Lines : Rhomboids (facial skin)</code></li>
          <li><code>Facial Skin : Rhomboids / Zig-zag pattern</code></li>
          <li><code>Miscellaneous : Rhomboids / Zig-zag pattern</code></li>
        </ul>
      </td>
    </tr>
  </table>
</details>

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