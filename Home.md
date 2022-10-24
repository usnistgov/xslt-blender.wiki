# XSLT Blender - overview

XSLT Blender is a mix of old-school and newfangled document processing logic, delivered safely to your browser for local use.

An HTML page with some lightweight Javascript provides an application space. The contents of the page, however, are not provided statically, but rather are generated dynamically from a source data file (encoded in XML), typically although not necessarily loaded by the user. This dynamic production enables pages that are pre-wired for application logic, while never requiring any data be moved off the user's system, since the application has come to the user. Small code bases can underlie logic customized and tuned to the use case, and deployment requires only a plain web server. Applications well-suited for the framework include preview/display, analytic applications, 'reflection', data and code polling and auditing, anonymization/sanitization, and a host of others. See [the portal](https://pages.nist.gov/xslt-blender) for demonstrations.

[Architecture](Architecture) - Applications delivered from this portal use the same libraries, but each one is distinct and independent. The architectural pattern they follow is the same. It is optimized for distribution of capability, not data - that is, this is not about publishing information at scale, but about making tools available that let people use the information they have, in new and better ways, safely, securely and maintainably. Because all the components are standards-based, they can also be factored out and reused in other systems.

[Assessment](Assessment) - An XSLT-based system, designed to consume XML data, is layered and standards-based, so assessing it requires a holistic approach.

The technology stack is implemented in Typescript, Javascript, CSS, and XSLT, with additional XML resources. It presumes commodity tooling in your browser as described in [Architecture](Architecture) page. An assessment can be made of an individual project, while the same assessment of the library and dependencies will serve for any project, taking into consideration its use case.

[Controls](Controls) - See this page for a review of some SP 800-53 controls supported by this system.

