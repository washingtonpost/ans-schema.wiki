# Features

## Self-Describing Json

As per this article http://snowplowanalytics.com/blog/2014/05/15/introducing-self-describing-jsons/ ANS object should be more "self-describing", meaning that systems can discern the schemas from the objects themselves without needing to know in advance what schema the object should validate against.

### Questions
* Should the "type" field we currently use on many top-level ANS objects (story and story-element types) resolve to a JSON schema?
  * Onboarding response; We like the idea of adding the schema to the document, but we would prefer to store the schema in a field called $schema that is part of the document, not a wrapper around the document. It would be great if the schema $ref's also pointed to specific 1-1-1 versions instead of just v0_4.
* Should we add a separate field to indicate all schemas this object is expected to implement? `"$schemas": [ "story-element.json", "text.json" ]` This could be useful in distinguishing between saveable, publishable, and renderable objects, as well as being an important step towards ANS extensibility independent of the Washington Post.
  * Onboarding response; A document will normally make use of many schemas. Listing them all seems like a lot of overhead. I could see some value in identifying the top level: story, gallery, etc.  But that could be done with the $schema field.

## Attributed Text

Twitter's format has been suggested for saving markup in text: (https://dev.twitter.com/overview/api/entities-in-twitter-objects). This would suggest removing all HTML from text elements, allow easier use of ANS in native apps, and could also be used for internal purposes, such as annotations.
  * Onboarding response; We have been trying to do this, that is what we use additional_properties for.  But to say mark-up can not be in ANS is a little extreme. I'm worried that would limit our ability to quickly respond to customer requests.  

## State Validation

Multiple schemas may be necessary to validate objects in various stages of their lifetime.

## Relationships

Relationships between elements have been suggested in various ways, most prominently on our developer blog: https://developer.washingtonpost.com/pb/blog/post/2015/11/17/technical-considerations-on-the-structure-of-content/

The relationship model could also run deeper, however. A document is also related to its elements. One use case of tracking dependencies between elements and the document is that some documents rely critically on particular embeds or features that are not supported on some platforms (For example, in Facebook Instant Articles or AMP).  Being able to denote a dependency between a particular content element, possibly in combination with a properly set or derived "channel" property, could help automatically filter out articles that cannot be rendered from platforms where they will not render.

# Timeline

Current intention is to standardize and migrate all users to v0.5 sometime in mid-2016.