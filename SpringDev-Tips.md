1. some unresolved issue, try 
mvn dependency:purge-local-repository

If that doesn't work, try remove your local repo on that machine (~/.m2/repository/org/springframework) and run mvn package again.


2.if maven dependency not update in spring project

You can right-click on your project then Maven > Update Snapshots.

