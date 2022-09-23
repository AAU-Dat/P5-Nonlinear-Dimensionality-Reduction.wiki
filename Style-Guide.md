For this project the following basic style guides apply. These guides represent a minimum level of rules that must always be adhered to.

# Basics
The project generally uses camelCase and PascalCase, except where otherwise noted.  
Files created for documentation must include the date in the file name.  
File names must be kebab-case (This is for the sake of github and LaTeX).

## Wiki
Should we have rules for wiki format?

## Python/code
Names in code may not be abbreviations.  
Variables and functions use camelCasing. (snake_case seems to be standard python, do we want to use this instead?). Classes use PascalCasing.

## LaTeX/report
Files and labels use kebab-case / snake_case (Up for discussion)  
Labels must be prepended with a 3 letter abbreviation of the type the label refers to and a colon. For example a section label would be sec:this-is-a-section-label, or tab:this-is-a-table-label. Make a todo if something is missing the report.

### TODO
Create a linter or autoformat rules to catch egregious errors.