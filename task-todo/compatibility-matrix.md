# Update/maintain Condition Compatability system
## Description
- CM2 uses long strings with special syntax to create complex boolean test for ingame status.
- Many of the sub-strings are mutually exclusive in-game, but no tool exists to check, and no knowledgebase of them has been written.
- matrix.code is our custom built compatibility check system.
- condition reference are in the 'reference' directory
- condition API documentation is in 'syntax' directory

## TASK
- Update matrix.code to also handle long concatenated condition strings - it currently only handles lists of strings.
- Consider wether update GetCompatibilityConflicts to take either datatype (string vs list) or to just make new similar method for 'string' input