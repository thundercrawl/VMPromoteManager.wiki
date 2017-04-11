1a. some unresolved issue, try 
mvn dependency:purge-local-repository

If that doesn't work, try remove your local repo on that machine (~/.m2/repository/org/springframework) and run mvn package again.

1b. still some special unresolved issue for anyclass
 -identify where the class in the jar
 -then remove the folder in the mvn repository unnder <user folder>/.m2/repository

2.if maven dependency not update in spring project

You can right-click on your project then Maven > Update Snapshots.


3. add the controls and setting in spring to user the application.properties

http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#common-application-properties
