## Conceptual Design

Harvesting Use Case

- use our linked data stack (avoid SPARQL)
- community non-specific
- link content across domains using non-information URI
- how do we expose the resources??? How about an info page? Support RDF or JSON-LD

Issues:

- will they use our resolution model (i.e. info page???)
- do we rely on /id/ URI template

Same linked data store, we’ll distinguish using metadata

### Implementation Notes:
- use the same linked data store, we’ll distinguish links using metadata
- use our linked data stack (avoid SPARQL)
  - "harvester" to be implemented as a non-information resource (NIR) [a landing page]
    - the alternative is to build a middleware that leverages SPARQL API
    - we are not concerned with how the "harvester" is developed
    - 
- community non-specific
- link content across domains using non-information URI
- GWML, HY_Features

### Issues:
- how do we expose the resources?
- how about an info page? Support RDF or JSON-LD
- will targets use our resolution model (i.e. info page)?
- do we rely on /id/ URI template?
- HY Features not fully encoded
- Dave is asking Rob to complete it
- add relation to /info/ pages to "harvester"

### Next Steps:
- joost to mock up landing page
  - links to other harvesters
  - will have representations of cross border linkages

harvester > representation(s) > cross-border relations
    |
x harvester > *representation(s) > cross-border relations

*you can have different representations for a domain
