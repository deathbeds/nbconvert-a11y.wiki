this project establishes accessible authoring practices for the html representation of computational notebooks, more specifically documents complying with the [jupyter notebook format]. accessible practices for notebooks are important to understand because they are increasingly common portals for computational literacy practices in education and business. unfortunately for assistive technology users, the adoption of computational notebooks has continued undeterred without any accessibility foundations. consequently, all notebooks have inaccessibility that limit the quality of the notebook experience for assistive technology users, they do not benefit from the same literacy gains that abled users do. in general, notebook interfaces are accessibility anti-patterns and this thorough exploration of notebook accessibility brings long needed redress.

first and foremost, notebooks are literacy tools that advance both reading and writing skills. historically, notebook development has been focused on sub-second interactive features (eg code completion, reactive interfaces, interactive visualization), and this disproportionate interest in interactivity belies the enduring qualities of the notebook that ensure future access.  the neglected  development into the reading qualities of the same document. we can see varying opinions for html notebooks in sphinx or mkdocs documentation, but, again, accessibility requires retrofitting. experienced notebook users can attest to gaining literacy through the repeated work of interactive computing, but the lack of accessibility considerations means that this experience is limited to abled users. disabled users are required to use a variety of bespoke tools, these niche tools tend to lack the :eyes: to make enough bugs shallow. popular upstreams need to integrate accessible developer experiences otherwise disabled people cannot share the same cooperative benefit of open source. inaccessibility is harmful.

the `nbconvert-a11y` spun out of the notebooks for all project. these projects are successful because the design decisions begin with accessibility and include affected disabled people. the dual mission of literacy and accessibility provide non-technical constraints to answer our technical questions. this is good because technology rarely fixes technology.

we view literacy acquisition through the lens of technical disability. within a discipline, not knowing or lacking language is a technical disability and learning is a therapy. we must learn to discover information about people, places, and things; further, we learn acquire language through a community culture to ask better questions. literacy journeys begin with a need for access and, more generally, accessibility. these are the motivations for accessible html authoring practices for computational notebooks. this is where the literacy journey will begin for most abled and disabled people. 

## accessible reference implementation

[ARIA practice guides](APG) are _tentative_ best practices for developing common components.
APG will be a beacon for the choices we choosing the proper semantics to present a notebook to assistive technology.

### first principle reference implementations

ARIA first principles encourage use semantic html elements to achieve the most assistive experiences for disabled users. this requires use to think about the meaning of each components and mapping it to an html standard.

### second principle reference implementation

the flagship `nbconvert-a11y` templates is the most flexible accessible html rendering that uses a `table` element to present the notebook in the context of its structured data. this approach allows us to achieve each of the first principle assistive experiences into a single implementation.

## notebook inaccessibility

computational notebooks serve as a containers narrative and code, but more generally they contain collections of hypermedia and hypertext. the generous ability to include any hypermedia from any vendor means that inaccessibility is inevitable especially when we rely on inaccessible upstreams. notebooks take on all the inaccessibilities an author chooses which is why is critical that the baseline notebook interface be accessible. our accessible baseline allows to measure inaccessibility; this work produces awareness for upstream accessibility and reference implementations for the expected experiences. 

[jupyter notebook format]: #