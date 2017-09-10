# Find circular references using recursive CTE
I'm facing a database with circular references and was wondering if I could detect them by script.
The presented solution is for MS SQL Server, but I think it can be adapted easily for other RDBMS as long as they support recursive CTE.

## Circular references
There are 3 types of circular references that come to my mind:
1. true circles, endless loop: A -> B -> C -> A
1. self-references, parent-child
1. other circular-references

### true circles, endless loop: A -> B -> C -> A
Welcome to a chicken-egg situation and good luck entering data! These will be detected soon, so let's not worry about them.

### self-references, parent-child
These are unproblematic. Just add a check-constraint to ensure that the parent-id is not the child-id itself.

### other circular-references
These are the ones that we want to detect!
![Circular Reference](https://github.com/Wuodan/sql_circular_references/blob/master/doc/img/circref_project.png)

![https://azure.microsoft.com/en-us/blog/finding-circular-foreign-key-references/](http://acom.azurecomcdn.net/80C57D/blogmedia/migratedblogimages/1777.clip_5F00_image0024_5F00_thumb_5F00_51EA51CF.png)

![https://www.codeproject.com/Articles/38655/Prevent-Circular-References-in-Database-Design](https://www.codeproject.com/KB/database/circular_reference/circular_reference_example1.gif)