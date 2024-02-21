`nbconvert-a11y` is a work in progress towards accessible html representation of computational notebooks, more specifically documents complying with the [jupyter notebook format]. accessibility practices for notebooks have historically been ignored. we must design these interfaces to be accessible because they are increasingly common portals for computational literacy practices in education and business. unfortunately for assistive technology users, the adoption of computational notebooks has continued undeterred without any accessibility foundations; this is an inaccessibility that cumulatively harms marginalized communities of disabled learners. now, all notebooks have inaccessibilities that limit the quality of the notebook experience for assistive technology users, their literacy gains will suffer disproportionately when they use inaccessible systems, like most interfaces, notebook interfaces, are accessibility anti-patterns and this studies of their structure and semantics will bring long needed redress to assistive technology users.

first and foremost, notebooks are literacy tools that advance both reading and writing practice. to date, a lot notebook development has focused on hyper-interactive features (eg code completion, reactive interfaces, interactive visualization), and this disproportionate interest in interactivity belies the enduring qualities of the notebook document which is critical to ensures future access.  the neglected  development into the reading qualities of the same document. we can see varying opinions for html notebooks in sphinx or mkdocs documentation, but, again, accessibility requires retrofitting. experienced notebook users can attest to gaining literacy through the repeated work of interactive computing, but the lack of accessibility considerations means that this experience is limited to abled users. disabled users are required to use a variety of bespoke tools, these niche tools tend to lack the :eyes: to make enough bugs shallow. popular upstreams need to integrate accessible developer experiences otherwise disabled people cannot share the same cooperative benefit of open source. inaccessibility is harmful.

the `nbconvert-a11y` spun out of the [notebooks for all] project. these projects are successful because the design decisions begin with accessibility and include affected disabled people. the dual mission of literacy and accessibility provide non-technical constraints to answer our technical questions. this is good because technology rarely fixes technology.

this project makes accessibility a foremost priority. so much so that we view literacy acquisition through the lens of technical disability, and, as a result, demand equitable accessible developer experiences. within a discipline, not knowing or lacking language is a manufactured technical disability and filling this lack requires assistive technologies. we must learn to discover information about people, places, and things; further, we acquire language through community culture learning to ask better questions and gain more knowledge. literacy journeys begin with a need for access and, more generally, accessibility. these are the motivations for accessible HTML recommendations for computational notebooks. this is where the literacy journey will begin for most people, and it will work best when accessibility is a guiding principle.

## accessibility standards and recommendations

we are effect by most aspects of the [web accessibility initiatives](https://www.w3.org/WAI/standards-guidelines/) when we deal in literacy; specifically:

1. [web content accessibility guidelines](https://www.w3.org/WAI/standards-guidelines/#wcag2)
1. [accessible rich internet applications](https://www.w3.org/WAI/standards-guidelines/#aria)
1. [mobile accessibility](https://www.w3.org/WAI/standards-guidelines/mobile/)
1. [cognitive accessibility](https://www.w3.org/WAI/cognitive/)
1. [WAI-Adapt](https://www.w3.org/WAI/adapt/) personalized content
1. [authoring tool accessibility guidelines](https://www.w3.org/WAI/standards-guidelines/#atag)
1. [collaboration tools accessibility user requirements](https://www.w3.org/TR/ctaur/)

there are further aspects like accessible audio/video, evaluation, and pronunciation. it will require several aligned groups to cover all these aspects of accessibility.

* [game accessibility guidelines](https://gameaccessibilityguidelines.com/)
* [chartability POUR-CAF principles](https://github.com/Chartability/POUR-CAF)

most often accessibility design falls under the purview of WCAG, we can design and use techniques that are suggested. however, the use of notebooks in scientific practices often means that we are working outside these accessibility standards. external principles like [POUR-CAF]() extend WCAG to consider heuristics for accessible data experiences.

### accessibility and style sheets

the predictable structure of the notebooks pairs well with css features.
we'll need to make decisions on css that are accessible.

the goal of this implementation is end user configuration, and css is a lower friction way to give visitors control of their experience.
some design decisions we make will become [css interfaces](https://ericwbailey.website/published/your-css-is-an-interface/) that to configure experiences.

## accessible reference implementation

[ARIA practice guides](APG) are _developing_ best practices for developing common components.
APG will be a beacon for the choices we choosing the proper semantics to present a notebook to assistive technology.

html is our matter when we create accessible experiments. designing reference implementations is a subtractive process to find the minimum html, css, and javascript required to describe an interface while satisfying automated testing constraints defined by the WHATWG living html spec and web content accessibility guidelines. 

### first principle reference implementations

the [first rule of ARIA](https://www.w3.org/TR/using-aria/#firstrule) is:

> If you can use a native HTML element [[HTML51](https://www.w3.org/TR/using-aria/#bib-html51)] or attribute with the semantics and behavior you require already built in, instead of re-purposing an element and adding an ARIA role, state or property to make it accessible, then do so.

a ARIA first rule design creates a reference implementation that relies on semantic web tags along with ARIA properties and roles to create a unstyled accessible implementation. this may not be the production implementation, but the effort in devising an ARIA first rule design will inform more complicated and styled interfaces. these reduced implementations set expectations that are easier to test and iterate on.

ARIA first principles encourage use semantic html elements to achieve the most assistive experiences for disabled users. this requires use to think about the meaning of each components and mapping it to an html standard.

currently, there are 4 templates with different DOM structures that in turn provide different cell navigation approaches with assistive technology:

1. landmark navigation
2. list navigation
3. table navigation
4. presentation navigation

the constrained Interactive Design Language for the semantic html specification does not allow for semantics to be changed from landmark to list semantics. in other words, these templates isolate specific navigation approaches and cannot be used in the same interface.

#### landmark navigation

in landmark navigation, all cells have an `aria-labelledby` attribute and `role=region`. landmarks are exposed to screen readers as ways to navigate a document. landmark semantics make sense for notebook cells because they are often referenced as landmarks (eg "the first cell", "markdown cell 3", "the last cell"). assistive technology users may prefer this approach or just be more familiar with. 

our template adds landmarks for table of contents, header, and footer. together the cells and the application will create a lot of landmarks, especially in a long notebook. this goes against accessibility  recommendations to reduce the number of landmarks on the page.

> Don't add too many landmarks to a page. Too many landmarks can make navigation more difficult and confusing.

>> [htmlhell](https://www.htmhell.dev/tips/landmarks/)

#### list navigation

list navigation is an approach to reduce the number of landmarks. list navigation represents cells as an order list. specifically for jupyter notebooks, these semantics make sense because ARE ordered. 

with list navigation, screen reader users can navigation by list items which provides more fine grained control that the landmark representation.

#### presentation navigation

presentation navigation is the null test. it removes any screen reader affordances to define the floor for accessibility.

### perceivable, operable, understandable, robust, flexible, assistive, and compromising

web content accessibility guidelines are the bare minimum for assistive literacy experiences. restricting development and design to these limited guidelines will not provide equity or even equality to assistive technology users. we must look outside of WCAG and find accessibility frameworks that do help us imagine what equitable experiences are:

1. [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/)
1. [Chartability and POUR-CAF principles](https://github.com/Chartability/POUR-CAF)
1. [Command Line Programs for the Blind](http://www.eklhad.net/philosophy.html)

computational notebooks are a data visualization; hell they are data visualizations contain data visualizations. turtles all the way down.

### table navigation and the ARIA second rule reference 

there are a lot of reasons to consider a notebook to be a table of cells with metadata:

1. the schema strictly defines notebook cells as a columnar data structure
2. a critical compromising (understandable, yet robust) failure of data visualization is not providing a table. 

  <!--cite this better-->

  > Description: A table must be provided that contains a human-readable version of the data the chart is based on. This may be excluded if the chart title, summary, context, or annotations are sufficient at conveying all relevant information contained in the chart.
  >> [No table (critical)](https://github.com/Chartability/POUR-CAF?tab=readme-ov-file#no-table-critical)
3. [<q>Tables are not pictures of data: they are catalogues of data to be perused, parsed, referenced and interrogated.</q>](https://alistapart.com/article/web-typography-tables/)

the ARIA first rule implementation designate the potential screen reader conformations a computational notebook may have. these implementations have semantic constraints that make it impossible to create multiple screen reader experiences in the same document.

the [ARIA second rule](https://www.w3.org/TR/using-aria/#secondrule) says:

> Do not change native semantics, unless you really have to.

our second rule implementations uses a `table` to represent the data structure of the notebook document. further, ARIA semantics are modified to create multiple screen reader experience sin the same document. this approach make flagship `nbconvert-a11y` templates the most flexible accessible html renderings. this approach allows us to roll each of the first principle assistive experiences into a single implementation; so we can choose a screen reader navigation technique or make it configurable for users. 

## notebook inaccessibility

computational notebooks serve as a containers narrative and code, but more generally they contain collections of hypermedia and hypertext. the generous ability to include any hypermedia from any vendor means that inaccessibility is inevitable especially when we rely on inaccessible upstreams. notebooks take on all the inaccessibilities an author chooses which is why is critical that the baseline notebook interface be accessible. our accessible baseline allows to measure inaccessibility; this work produces awareness for upstream accessibility and reference implementations for the expected experiences. 

## notebook literature and references


* [The Story in the Notebook: Exploratory Data Science using a Literate Programming Tool](https://marybethkery.com/projects/Verdant/Kery-The-Story-in-the-Notebook-Exploratory-Data-Science-using-a-Literate-Programming-Tool.pdf)
* [Mapping the Landscape of Literate Computing](https://pure.au.dk/ws/files/173226224/PPIG_2019_camera_ready.pdf)
* [Exploration and Explanation in Computational Notebooks](https://adamrule.com/files/papers/chi_2018_computational_notebooks_camera_ready.pdf)

prior design studies about notebooks neglected accessibility in their surveys. the links below are accessibility specific references.

* [Astronomy Notebooks for All](https://iota-school.github.io/notebooks-for-all/)
* [Notably Inaccessible](https://arxiv.org/abs/2308.03241)
* [JupyterLab Audit](https://github.com/jupyterlab/jupyterlab/issues/9399) [Jupyter Notebook Audit](https://github.com/jupyter/notebook/issues/6800)

[jupyter notebook format]: #
[notebooks for all]: https://github.com/Iota-School/notebooks-for-all