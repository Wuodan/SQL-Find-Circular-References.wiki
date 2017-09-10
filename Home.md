I'm facing a database with circular references and was wondering if I could detect them by script.
The presented solution is for MS SQL Server, but I think it can be adapted easily for other RDBMS as long as they support recursive CTE.

# Circular references
This is a circular reference:
![Circular Reference](https://github.com/Wuodan/sql_circular_references/blob/master/doc/img/circref_project_detail.png)
There are 2 paths from ProjectAssignment to Project, leading to potentially different results!
* ProjectAssignment -> Task -> Project
* ProjectAssignment -> ProjectTeam -> Project

There are 3 types of circular references that come to my mind:
1. True circles, endless loop: A -> B -> C -> A
1. Self-references, parent-child
1. Multi-table circular-references

## True circles, endless loop: A -> B -> C -> A
Welcome to a chicken-egg situation and good luck entering data! These will be detected soon, so let's not worry about them.

## Self-references, parent-child
These are unproblematic. If parent=null marks root nodes, then just add a check-constraint to ensure that the parent-id is not the child-id itself.

## Multi-table circular-references
These are the ones that we want to detect!
Here's another example:
![Example Detail Household](https://github.com/Wuodan/sql_circular_references/blob/master/doc/img/circref_household_detail.png)

# Identify multi-table circular-references