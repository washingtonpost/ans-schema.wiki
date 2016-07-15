### 'Owner' trait is being used to mean two different things

* Owner.id is the organization id of the document -- literally the client whose content api is storing the document.  But owner.name and owner.sponsored have a more semantic meaning, being tied to the actual copyright holder of the document. Separate these out?

### Representing published state: .status vs .additional_properties.published vs .revision.edition
* This is not at all clear or easy to work with.
