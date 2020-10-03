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

## Dates

The Text Information table in Archetype can be used to record dates in a way that can allow searches and filtering on the faceted search page.

## Illustrations

JSesh 'idealised' depiction of a sign can be attached to the illustration field of an Allograph record in the admin interface. The illustration will appear on the faceted search page (last column of the Graph result type).

