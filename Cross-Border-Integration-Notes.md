Conceptual Design

Harvesting Use Case

- use our linked data stack (avoid SPARQL)
- community non-specific
- link content across domains using non-information URI
- how do we expose the resources??? How about an info page? Support RDF or JSON-LD

Issues:

- will they use our resolution model (i.e. info page???)
- do we rely on /id/ URI template
- 


Same linked data store, we’ll distinguish using metadata



### Implementation Notes:
- use the same linked data store, we’ll distinguish links using metadata
- use our linked data stack (avoid SPARQL)
  - "harvester" to be implemented as a non-information resource (NIR)
    - the alternative is to build a middleware that leverages SPARQL API
- community non-specific
- link content across domains using non-information URI

### Issues:
- how do we expose the resources?
- how about an info page? Support RDF or JSON-LD
- will targets use our resolution model (i.e. info page)?
- do we rely on /id/ URI template?