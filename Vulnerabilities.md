While vulnerabilities in general may be a ["real thing"](https://github.com/usnistgov/vulntology), it also proves difficult to define, describe and sometimes even characterize vulnerabilities in the abstract. All vulnerabilities must be understood in context.

This is fairly simply illustrated by thinking of a hypothetical vulnerability: you have given out too many copies of your house keys, and now too many friends and relations have them and you don't know who. But you also don't lock your house. The "missing keys" problem can be mitigated by replacing your locks and not sharing copies of the new keys. But if you still don't lock your house, you are not actually reducing your risk of people entering uninvited.

XSLT-based systems are similar. Defending the inside is not worthwhile if the perimeter is not defended, or if nothing requires defending. XSLT-based systems are most easily defended by not doing things that get you into trouble. If you avoid doing the bad things, the system itself is designed to provide a high measure of safety, by default. In this respect, XSLT 1.0 is kind of the child safety seat of Internet technology. Use it and you won't do things by accident that you really shouldn't be doing. This applies not only to data security but indeed, often, to efficiency and maintainability as well. In 2022, leaving side the self-fulfilling perspective of "not being able to find talent", for anyone XML and XSLT are regarded by anyone as particularly "risky" from a data security or indeed any point of view, is both paradoxical and regrettable, perhaps reflecting scary reputations more than real experience, when considered in view of the kinds of actual problems caused by bad software -- but not by any particular technology stack.

By another analogy, this would be as much to say as that because terrible buildings have sometimes been constructed out of concrete, therefore concrete is a terrible building material. Effectively this means that one never learns the actual properties of concrete, how to build things out of it, and when to use other materials along with it, or instead.

# XSLT Blender vulnerabilities

## Operational context of XSLT Blender applications

Two modes: (1) experimental/evaluative/analytical vs (2) actual use case

Use case (1) includes reverse engineers but also system assessors. See [[Assessment]]. If you are in this category, by definition, any bugs or vulnerabilities you can find constitute information, not problems. Please report any findings to the Issues board. Success!

Use case (2) may usually define a smaller subset of users, although for some XSLT Blender applications, it could be the majority. Assessment focus should arguably be on these users since to the extent that vulnerabilities are realized (actually exploited), these are the people and systems likely to be adversely affected.

# XSLT 1.0 soft spots and defenses

[list hypothetical or purported soft spots and mitigations or defenses]

# XML soft spots and defenses

[list hypothetical or purported soft spots and mitigations or defenses]

"Ten thousand laughs" attack. Illustrate with example?

[Build tests in XSLT Blender of underlying processors wrt malicious inputs?]

