# XSLT Blender Assessment

Assessing this application pattern, or one of these applications, for security exposure and risks.

## Risk profile

What does failure mean? Assume (worst case scenario) this project deploys code with bugs in it. What could happen?

* Browser runtime errors resulting in defective page displays. If we deploy an XSLT with errors, you could see red boxes in your output or just empty spots.
* Failure to deliver results ("hang") - again, DOS limited to browser runtime. Assuming we mess up somehow, one of these applications might crash your browser, but not your entire system.
* Delivery of wrong results

What it doesn't mean -

* Data exposure or leakage (assuming the browser is secure)
* Wider system effects including runaway effects

## From outside in

... tbd ...


To the extent that the latter two issues occur at all, they are relatively easy to defend against both by developers and users.
