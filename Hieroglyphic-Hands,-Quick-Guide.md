## Bookmarks

* [Editorial website](https://hierohands-stg.kdl.kcl.ac.uk/) (don't forget to log in first to see all the content)
* [Editorial backend (also called 'admin interface')](https://hierohands-stg.kdl.kcl.ac.uk/admin/)
* [Page to refresh the search index after modifying the content](https://hierohands-stg.kdl.kcl.ac.uk/digipal/search/index/)

## Data schema mapping

Hierarchy of physical locations for hieroglyphs:

| City           | Tomb   | Chamber | Wall | Register | D. Section | Column | Sign Group | Sign |
| -------------- | ------ | ------- | ---- | -------- | ---------- | ------ | ---------- | ---- |
| Deir el-Medina | TT359, | F       | 6-7. | II.      | 8;         | 1.     |            | 10   |


Suggested correspondence between the hierarchy of hieroglyphic concepts and Archetype entities:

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

5/10/2020: note that the records currently entered in the database don't yet reflect this new mapping. Please try out this new mapping with one or two decorum sections and let KDL know when ready for review.

## Dates

The [Text Information](https://hierohands-stg.kdl.kcl.ac.uk/admin/digipal/text/) table in Archetype can be used to record dates in a way that can allow searches and filtering on the faceted search page.

## Illustrations

### Idealised Graph

JSesh 'idealised' depiction of a sign can be attached to the illustration field of an [Allograph record in the admin interface](https://hierohands-stg.kdl.kcl.ac.uk/admin/digipal/allograph/). The illustration will appear on the [faceted search page](https://hierohands-stg.kdl.kcl.ac.uk/digipal/search/facets/?page=1&result_type=graphs) (last column of the Graph result type).

### Ductus

An illustrative picture of the ductus can be attached to any [annotation in the admin interface](https://hierohands-stg.kdl.kcl.ac.uk/admin/digipal/annotation/). Click on the first column of the annotation you'd like to edit then, on the form, use the Ductus Illustration field to upload an image.

The illustration is displayed in one of the [last columns of the Graph search results](https://hierohands-stg.kdl.kcl.ac.uk/digipal/search/facets/?page=1&result_type=graphs).

## Sign groups

There is a single generic Ontograph, Character and Allograph record to represent any type of sign group. When annotating, it is recommended to draw the Sign Groups **before** its constituent signs. 

The rectangle around any constituent sign within a group must be fully contained within the boundaries of the rectangle of the sign group. This won't be possible in two cases: when the signs of a word is split across consecutive columns or when a sign is 'attached' to the previous or next group. This is a current limitation of the Archetype annotation system.

On the search page, when you select the "Graph" result type:
* the Sign Group column shows the thumbnail of the group each sign belongs to
* the search results can be filtered by Sign Group by selecting 'sign group' under the 'character' facet on the left hand side.

## Translation, Transliteration and Manuel de Codage

On the image annotation page, when you double click an annotation, a small descriptive window pops up. The last tab is called "notes" and contains two text inputs: display note and internal note.

The public note can be used to record the translation (tla), transliteration (tli) and manuel de codage (mdc). For instance sAF would be recorded like this:

mdc: saF

Make sure that:
* the tla, tli or mdc appears right at the begginning of a new line and is followed by a colon;
* the value follows the colon and there is nothing else after it on that line;
* you always save the modification after a change by clicking the little green tick icon in the top left corner of the popup;

Most characters are allowed in the value, including space and punctuation marks.

Those three values will appear under separate columns on the Graph search results page.
You can also search for the value directly. E.g. type saF in the search box on the search page.

