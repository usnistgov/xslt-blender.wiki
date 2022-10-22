# Controls

NIST SP 800-53 describes a number of controls that are directly supported by the architecture and implementation of this system.

## Controls listing

The security posture of an XSLT system must be understood, like all systems, in its operational context.

Any system can be used insecurely. But some systems are easier to use securely than others.

In other words, how you use it makes all the difference, while at the same time, some simple principles and precautions applied at a deeper level - in the system's design and deployment - can also make a huge difference, by protecting you and your data by default, and by architectural and design features that "build in" data safety (and broader system security), not just excluding them as "not a problem" (which inevitably means someone else's problem).

The following synopsis lists SP 800-53 controls supported, broadly, by these applications, in their design, development and maintenance.

### AC-6 Least Privilege

Inasmuch as all applications run entirely within the browser, access controls applying to the browser also apply to these applications. Browser controls regarding cross-origin scripting and resource sharing apply to these applications as well.

### CM-7 Least Functionality

XSLT provides a 'functional black box' limited in interaction with the system. There is basically nothing that an XSLT engine can do other than hang up, error out, or deliver a result in a known form -- in the case of XSLT Blender, a DOM (document object instance).

#### CM-7(6) Confined Environments with Limited Privileges

#### CM-7(7) Code Execution in Protected Environments

#### CM-7(8) Binary or Machine Executable Code

[nb: the control provides for executing code when the source is given, as on this site]

### CM-10 Software Usage Restrictions
#### CM-10(1) Open-source Software

### SA-11?

### SC-2 Separation of System and User Functionality
### SC-6 Resource Availability
### SC-7 Boundary Protection
### SC-27 Platform-independent Applications
### SC-36 Distributed Processing and Storage

### SI-10 Information Input Validation

Generally, all inputs to an XSLT Blender application will be constrained to XML formats, that is using XML syntax. In itself this provides a level of input validation because syntactically incorrect inputs, failing to parse, will never be presented to the XSLT engine for processing.

Additionally, particular XML vocabularies can be validated, and particular projects may leverage this in their handling of these formats, relying on input validations to bound 'known' from 'unknown' inputs, for example to produce errors or warnings for the latter.

### SI-10(3) Predictable Behavior

Since XSLT engines are compliant to an external specification, and many XSLT 1.0 processors have been written, conformance is relatively easy to test. Consequently XSLT 1.0 engines are highly predictable, both in principle, and in actuality as soon as a runtime configuration is known.

#### SI-10(5) Restrict Inputs to Trusted Sources and Approved Formats

Many projects will leverage this control enhancement. For example the STS Viewer returns "no good" for inputs not recognized as NIST STS format.
