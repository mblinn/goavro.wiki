# Namespace Handling Woes

Namespace handling, and some of the other name handling, is goavro is currently a bit horken.  It's inconsistent both with the spec and the Java implementation.  In the the current master (https://github.com/linkedin/goavro/tree/ad9aa16a0ebf65af62bf3a49881a0c63340e6caa as of this writing), there's even a failing test related to namespace handling, huzzah!

Anyhow this page explains the situation, a fix I made, and a fix that still needs to be made.

This is based on my reading of the Avro spec here - https://avro.apache.org/docs/1.7.7/spec.html#schemas, with an attempt to validate against the corresponding Java implementation as the assumed most-cannonical implementation

# The Story Thus Far

Avro fairly precisely specifies a name format that applies in several situations.

1. as a name for a named type (record, fixed, enum)
2. as a name for a field in a record
3. as the name for a field in an emum

A name, quoth the spec, must:

> start with [A-Za-z_]
> subsequently contain only [A-Za-z0-9_]

Additionally, avro specifies a fullname, that is, a name prepended with a namespace.  The definition of a namespace is:

> A namespace is a dot-separated sequence of such names 

Per my reading of the spec, and the Java implementation, a fullname may be used for 1, that is, as a name for a named type but *may not* be used for 2 or 3.

As an example the following is valid:

    {"namespace": "tst.example",
      "type": "record",
      "name": "tst.someother.User",
      "fields": [
          {"name": "aName", "type": "string"}
      ]
    }

but this one is not

{"namespace": "tst.example",
 "type": "record",
 "name": "tst.someother.User",
 "fields": [
     {"name": "invalid.spot.for.a.fullname.aName", "type": "string"}
 ]
}

because a fullname cannot be used for a field name

so the validation that a name is passed through is context dependnt, and must be split into contexts where a fullname is allowed and where a fullname is not, with appropriate validation rules for each 
