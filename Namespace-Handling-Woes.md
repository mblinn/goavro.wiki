# Namespace Handling Woes

Namespace handling, and some of the other name handling, is goavro is currently a bit horken.  It's inconsistent both with the spec and the Java implementation.  In the the current master (https://github.com/linkedin/goavro/tree/ad9aa16a0ebf65af62bf3a49881a0c63340e6caa as of this writing), there's even a failing test related to namespace handling, huzzah!

Anyhow this page explains the situation, a fix I made, and a fix that still needs to be made.

This is based on my reading of the Avro spec here - https://avro.apache.org/docs/1.7.7/spec.html#schemas, with an attempt to validate against the corresponding Java implementation as the assumed most-cannonical implementation

# The Story Thus Far

