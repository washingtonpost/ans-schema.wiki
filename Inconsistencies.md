### 'Owner' trait is being used to mean two different things

* Owner.id is the organization id of the document -- literally the client whose content api is storing the document.  But owner.name and owner.sponsored have a more semantic meaning, being tied to the actual copyright holder of the document. Separate these out?

### Representing published state: .status vs .additional_properties.published vs .revision.edition
* This is not at all clear or easy to work with.

### Plural vs singular?
* "headlines" and "subheadlines" are plural, as is "content_elements" and "taxonomy.sites"
* "description" is singular, even though there can be multiple ones
* "comments" is plural, even though it is only one (largely unused) object; similar deal with "corrections"

### Everything about operations.