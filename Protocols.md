# Version Identification

Following PEP440 conventions lets try to go with
_major.minor.micro_
where 
* _major_ signifies a large development step change
* _minor_ signifies a new feature (or numerous bug fixes)
* _minor_ signifies a bug fix or series of bug fixes
I think at this point we won't bother with a(lpha) and b(eta) suffixes.

# Style Guide

I'm trying to keep the code as clean as possible, before committing any code changes I run PyLint to flag any dubious syntax or variable naming. Other options would be to use Pycodestyle, but I've opted for PyLint as it's the default within Spyder. An open [ticket](https://github.com/jdha/PyNEMO/issues/29) at the moment is to explore the use of [Python/Black](https://black.readthedocs.io/en/stable/) to help with the formatting.

# Code development

Any development, bug, update should be registered using the issue tracker. Assign the issue to the PyNEMO project (along with an issue type and assignee) and it will automatically appear on the [PyNEMO Project](https://github.com/users/jdha/projects/1) web page. When committing any code, link the commit to the issue it address using the suggested [protocol](https://help.github.com/en/articles/closing-issues-using-keywords). For example: (Closes #123). This will automatically close the ticket and move it to the 'Done' column of the project page. If the commit is working towards closing an issue, please note the issue number in the commit message. Hopefully this will make the process more trackable.