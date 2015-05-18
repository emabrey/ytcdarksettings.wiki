# Commit Message Template

Collaborators of this project may wish to utilize the provided git commit message template to remind them of the commit style and rules of this project. If a commit does not follow the rules outlined within the template it will be modified to comply if possible or rejected as non-compliant if it is deemed unmodifiable.

##Usage

Save the message template as a text file to your local filesystem (mocked here as */path/to/commitTemplate.txt*). Then edit the `commit.template` git configuration variable at the desired scope to point to the file you just created.

To modify `commit.template` for the git repo of this project, execute the following command from within that repository:

`git config --local commit.template /path/to/commitTemplate.txt`

If you wish to use this template for more than this project, you can swap "--local" for "--global" or "--system" where appropriate.

## Template Contents

```
########################################################################
#   How to write commit messages                                       
########################################################################
# - Remember the committing ABCs: Atomic, Brief, and Complete
# - Start subject line with capitalization and end without punctuation
# - Line character lengths (marked below): subject="50|"; body="72|"
# - Summary uses imperative mood and body includes all changes
# - The body explains WHAT and WHY; not HOW (code is self-evident)
# - <verb> - <msg> using verbs: Add, Remove, Refactor, Fix, and Modify
###############################################50|###################72|
```