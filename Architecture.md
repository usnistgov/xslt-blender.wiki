# XSLT Blender Architecture

Coming soon: full breakdown of the XSLT Blender component architecture, with a description of data flow.

Also planning to discuss how the architecture mitigates and defends against certain vulnerabilities (and see also the page on [[Controls]]).

Topics of interest include:

- Process insulation and the browser runtime
- Layered systems: XSLT 1.0 and advantages of a 4th-gen domain-specific language for transformations, combined with declarative design
  - interactivity and page behavior/display can be pushed out to Javascript/CSS
  - transformations can be focused on what they do well, which nothing else does as well (tree casting / elaboration)
- Static vs dynamic components
- Deployment; caching; air-gapping
- Code transparency and auditing see also [[Assessment]]
- Reusability (same XSLTs, different applications)
