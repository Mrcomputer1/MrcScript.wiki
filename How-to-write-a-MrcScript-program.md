# How to write a MrcScript program

## Layout
```json
{
    "imports": ["import1", "import2"],
    "globals": [ ["globalname", "globalvalue"] ],
    "program": [
        program line here
    ]
}
```

## Variables
Instead of a string
```json
[ ["log"], "string" ]
```
use
```json
[ ["log"], ["var", "variablename"] ]
```
you can replace var with global for a global

**ONLY SOME FUNCTIONS SUPPORT VARIABLES

## Example program to print name of user
```json
{
    "program": [
        [ ["read"], "What is your name?", "name" ],
        [ ["log"], ["var", "name"] ]
    ]
}
```
Output
```
What is your name?my name
my name
```