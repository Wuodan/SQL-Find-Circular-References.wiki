# Find circular references by SQL
This is a circular reference:
![Circular Reference](https://github.com/Wuodan/sql_circular_references/blob/master/doc/img/circref_project_detail.png)
There are 2 paths from ProjectAssignment to Project, leading to potentially different results!
* ProjectAssignment -> Task -> Project
* ProjectAssignment -> ProjectTeam -> Project

## Quick steps
1. Run the script [SQL-Find-Circular-References/src/main/sql/findCircularReferences.sql](findCircularReferences.sql) 
2. You should get a list of circular references like this:

sourceSchema | sourceTable | targetSchema | targetTable | path
--- | --- | --- | --- | ---
dbo | Project | dbo | ProjectAssignment | dbo.Project -> dbo.ProjectTeam -> dbo.ProjectAssignment
dbo | Project | dbo | ProjectAssignment | dbo.Project -> dbo.Task -> dbo.ProjectAssignment


I'm facing a database with circular references and was wondering if I could detect them by script.
The presented solution is for MS SQL Server, but I think it can be adapted easily for other RDBMS as long as they support recursive CTE.

# Circular references
## Types of Circular References
There are 3 types of circular references that come to my mind:
1. True circles, endless loop: A -> B -> C -> A
1. Self-references, parent-child
1. Multi-table circular-references

### True circles, endless loop: A -> B -> C -> A
Welcome to a chicken-egg situation and good luck entering data! These will be detected soon, so let's not worry about them.

### Self-references, parent-child
These are unproblematic. If parent=null marks root nodes, then just add a check-constraint to ensure that the parent-id is not the child-id itself.

### Multi-table circular-references
These are the ones that we want to detect!
Here's another example:
![Example Detail Household](https://github.com/Wuodan/sql_circular_references/blob/master/doc/img/circref_household_detail.png)

## Characteristics of circular references
What identifies such circular references?
### Primary key referenced more then once
One element of such circles is a table, whose primary key is referenced by more then one other table.
### Foreign key to more then one table
On the other side of the circle is a table with FK references to more then one table.
### Several chains of PK-FK relations between those 2 tables
There is more then one path from the first to the second table.

# Find multi-table circular-references
So the question is: can we find such circular references by script?
Let's try ..

## Approach explained
1. List all PK-FK relations
1. Find PKs that are referenced more then once (reduces workload for next step)
1. Find all possible paths from those PK tables to any other table (using recursive CTE)
1. Identify problematic circles
1. Display result nicely :)


