# XSLT Blender - overview

XSLT Blender is a mix of old-school and newfangled document processing logic wrapped in a browser package.

[Architecture](Architecture) - Applications delivered from this portal use the same libraries, but each one is distinct and independent. The architectural pattern they follow is the same. It is optimized for distribution of capability, not data - that is, this is not about publishing information at scale, but about making tools available that let people use the information they have, in new and better ways. Because all the components are standards-based, they can also be factored out and reused in other systems.

[Assessment](Assessment) - An XSLT-based system, designed to consume XML data, is layered and standards-based, so assessing it requires a holistic approach.

The technology stack is implemented in Typescript, Javascript, CSS, and XSLT, with additional XML resources. It presumes commodity tooling in your browser as described in [Architecture](Architecture) page. An assessment can be made of an individual project, while the same assessment of the library and dependencies will serve for any project, taking into consideration its use case.

[Controls](Controls) - See this page for a review of some SP 800-53 controls supported by this system.

