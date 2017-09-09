I'm facing a database with circular references and was wondering if I could detect them by script.
The presented solution is for MS SQL Server, but I think it can be adapted easily for other RDBMS as long as they support recursive CTE.

# Circular references
There are 3 types of circular references that come to my mind:
1. true circles, endless loop: A -> B -> C -> A
1. self-references, parent-child
1. aaaa