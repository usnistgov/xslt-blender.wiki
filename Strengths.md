This technology stack has some peculiar strengths.

# Security advantages of the architecture

Client-side processing means no data exfiltration, ever!

This can be tested by using any of these applications off line with no network connection, using only the page saved in your browser cache. Everything runs because all the necessary data transmissions have been accomplished when the page with its scripts and resources are first loaded. The browser then provides the application runtime for processing whatever data the user chooses to make available, without relying on any other system anywhere. Since the network connection is no longer needed, it can be closed and the application runs the same.

# Separation of concerns

Assuming each of the separated concerns is addressed adequately, strong SOC provides for easier more sustainable maintenance.

It also makes it possible to deliver similar functionality within different application contexts, when useful, because code bases are more portable. Tweaking a CSS is easier than changing an XSLT; but the same XSLT might be used to good effect along with very different CSS.

# Integration with web tech / HTML

Relatively strong integration between XML/XSLT and web technologies continues to demonstrate the higher-order benefits of network effects acting at several levels, once we begin practicing meaningful data interchange. In particular, because CSS and Javascript are better than they used to be, these applications are better than they used to be. More generally, in the technical infrastructure supporting the data lifecycle, any advance at any level provides for improvements at all levels. This is entirely because of adherence to non-proprietary standard specifications, both by data creators and by the tools developers we rely on.

# Small code bases

XSLT is a verbose language if character count is the criterion. Nevertheless because it is declarative and because its processing model is highly optimized for the use case (*document transformation*, typically entailing map, filter *and* reduce operations in some combination), XSLT applications can frequently be small and succinct even when XSLT itself is not.
