# Version Identification

Following PEP440 conventions lets try to go with
_major.minor.micro_
where 
* _major_ signifies a large development step change
* _minor_ signifies a new feature (or numerous bug fixes)
* _minor_ signifies a bug fix or series of bug fixes
I think at this point we won't bother with a(lpha) and b(eta) suffixes.

# Style Guide

I trying to keep the code as clean as possible, before committing any code changes I run PyLint to flag any dubious syntax or variable naming. Other options would be to use Pycodestyle, but I've opted for PyLint as it's the default within Spyder.