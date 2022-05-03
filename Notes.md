# Input
An input directory contains:
- exactly one profile
- at least one constraints file
- any amount of vocabulary files

Furthermore:
- additional files that are not resources of the profile are ignored
  - be warned though: they will initially be read, so errors in them might affect runtime
- the resource artifacts are relative URLs pointing to the filename local to the directory
  - these must be specified as strings
  - here we possibly deviate from the standard: the intent is for them to be "downloadable", of which it is questionable whether it applies to reading files from the filesystem

Questions / issues:
- why not let the profile file be leading, instead of the directory?
  - this will skip reading unnecessary files (see above)