Part 1.
In what section is Checkstyle configured?
Checkstyle is configured in the plugin section

Where is the configuration file located?
The pom.xml file is located in the root folder

# Checkstyle Goals:
### checkstyle:checkstyle with false for failOnViolation
- 3 errors reported - build success
### checkstyle:check with false for failOnViolation
- 3 errors reported 
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[27,22] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[30,14] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[37,9] (coding) EmptyStatement: Empty statement.
- build success

### checkstyle:checkstyle with true for failOnViolation
[INFO] --- maven-checkstyle-plugin:3.0.0:checkstyle (default-cli) @ advanced-maven-demo ---
[INFO] Starting audit...
[ERROR] /Users/eliasjaghab/Desktop/Software Studio/advanced-maven-demo-8545s22/src/main/java/edu/studio/sample/ConsoleApp.java:27:22: Must have at least one statement. [EmptyBlock]
[ERROR] /Users/eliasjaghab/Desktop/Software Studio/advanced-maven-demo-8545s22/src/main/java/edu/studio/sample/ConsoleApp.java:30:14: Must have at least one statement. [EmptyBlock]
[ERROR] /Users/eliasjaghab/Desktop/Software Studio/advanced-maven-demo-8545s22/src/main/java/edu/studio/sample/ConsoleApp.java:37:9: Empty statement. [EmptyStatement]
Audit done.
[INFO] There are 3 errors reported by Checkstyle 6.18 with /Users/eliasjaghab/Desktop/Software Studio/advanced-maven-demo-8545s22/src/main/resources/checkstyle-config-studio.xml ruleset.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
### checkstyle:check with true for failOnViolation
[INFO] There are 3 errors reported by Checkstyle 6.18 with /Users/eliasjaghab/Desktop/Software Studio/advanced-maven-demo-8545s22/src/main/resources/checkstyle-config-studio.xml ruleset.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[27,22] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[30,14] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[37,9] (coding) EmptyStatement: Empty statement.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.012 s
[INFO] Finished at: 2022-03-21T20:44:10-04:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.0.0:check (default-cli) on project advanced-maven-demo: You have 3 Checkstyle violations. -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

### What is the difference?
Running checkstyle:check failed when setting failOnViolation set to true
### Where are the results stored?

# I dont see them?

# Part 2 Maven Site
### In what sections of the pom.xml do you see this customization?
The reporting element is around the plugin section inside the project tags






