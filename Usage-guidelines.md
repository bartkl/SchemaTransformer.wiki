An input directory contains:
- exactly one profile
- at least one constraints file
- any amount of vocabulary files

Furthermore:
- additional files that are not resources of the profile are ignored
  - be warned though: they will initially be read, so errors in them might affect runtime
- each resource file belonging to the profile is specified in the `hasArtifact` field of the `ResourceDescriptor` instance
  - the dxprof standard dictates this should be a "downloadable URL", but we 'abuse' this field to make local file references
    - either an (absolute)

 are using a relative URL (conforming [WhatWG](https://url.spec.whatwg.org/#relative-url-with-fragment-string)) to point to a file in the directory

Questions / issues:
- why not let the profile file be leading, instead of the directory?
  - this will skip reading unnecessary files (see above)