An input directory contains:
- exactly one profile
- at least one constraints file
- any amount of vocabulary files

Furthermore:
- additional files that are not resources of the profile are ignored
  - note that technically, they will be read, so errors in them might affect runtime
- each resource file belonging to a profile is pointed to by the `hasArtifact` field of the `ResourceDescriptor` instance
  - we simply use the filename,


Questions / issues:
- why not let the profile file be leading, instead of the directory?
- will this non-standard relative URL be compliant with other tools, and is one even guaranteed to be capable of outputting it as such?