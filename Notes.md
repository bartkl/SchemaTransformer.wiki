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
- instead of providing an input directory, ideally the input would be the file containing the profile individual, but this is not desired:
  - users don't call the script themselves, so there would have to be some means of identifying the profile-containing file in the directory
    - one option is to have the filename reflect this information, but that's far from ideal with users