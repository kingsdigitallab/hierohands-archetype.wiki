## Bookmarks

* [Editorial website](https://hierohands-stg.kdl.kcl.ac.uk/) (don't forget to log in first to see all the content)
* [Editorial backend (also called 'admin interface')](https://hierohands-stg.kdl.kcl.ac.uk/admin/)
* [Page to refresh the search index after modifying the content](https://hierohands-stg.kdl.kcl.ac.uk/digipal/search/index/)

## Data schema mapping

Hierarchy of physical locations for hieroglyphs:

| City           | Tomb   | Chamber | Wall | Register | D. Section | Column | Sign Group | Sign |
| -------------- | ------ | ------- | ---- | -------- | ---------- | ------ | ---------- | ---- |
| Deir el-Medina | TT359, | F       | 6-7. | II.      | 8;         | 1.     |            | 10   |


Correspondence between the hierarchy of hieroglyphic concepts and Archetype entities:

| Archetype            | Hieroglyphs          |
| -------------------- | -------------------- |
| Place                | City                 |
| Repository           | Tomb                 |
| Current Item (CI)    | Chamber              |
| Historical Item (HI) | ?                    |
| Item Part (IP)       | Wall                 |
| Image                | Decorum Section (DS) |
| Annotation           | Sign or Sign Group   |
| Graph                | Sign or Sign Group   |

The Picture attached to an Image record will be a composite of the actual decorum section and the ground floor on which the relevant wall is highlighted. This allows the user to always see the DS in context.

## Dates

The [Text Information](https://hierohands-stg.kdl.kcl.ac.uk/admin/digipal/text/) table in Archetype can be used to record dates in a way that can allow searches and filtering on the faceted search page.

## Illustrations

JSesh 'idealised' depiction of a sign can be attached to the illustration field of an [Allograph record in the admin interface](https://hierohands-stg.kdl.kcl.ac.uk/admin/digipal/allograph/). The illustration will appear on the [faceted search page](https://hierohands-stg.kdl.kcl.ac.uk/digipal/search/facets/?page=1&result_type=graphs) (last column of the Graph result type).

## Sign groups

There is a single generic Ontograph, Character and Allograph record to represent any type of sign group. When annotating, it is recommended to draw the Sign Groups **before** its constituent signs. The code from the manuel de codage can be recorded in the public note of the annotation, like this:

mdc_sAf

Make sure there is no space (only letters, numbers and underscore) and only one value per line in the note field.
