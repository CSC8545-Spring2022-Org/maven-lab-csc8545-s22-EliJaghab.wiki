# Part 1.
In what section is Checkstyle configured?
Checkstyle is configured in the plugin section

Where is the configuration file located?
The pom.xml file is located in the root folder

# Checkstyle Goals:
### checkstyle:checkstyle with false for failOnViolation
[INFO] There is 1 error reported by Checkstyle 6.18 with /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/src/main/resources/checkstyle-config-studio.xml ruleset.
[WARNING] Unable to locate Source XRef to link to - DISABLED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
### checkstyle:check with false for failOnViolation
[INFO] There is 1 error reported by Checkstyle 6.18 with /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/src/main/resources/checkstyle-config-studio.xml ruleset.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[0] (misc) NewlineAtEndOfFile: File does not end with a newline.
[WARNING] checkstyle:check violations detected but failOnViolation set to false
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS


### checkstyle:checkstyle with true for failOnViolation
[INFO] There is 1 error reported by Checkstyle 6.18 with /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/src/main/resources/checkstyle-config-studio.xml ruleset.
[WARNING] Unable to locate Source XRef to link to - DISABLED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

Produced a violation report in the /target folder

### checkstyle:check with true for failOnViolation
[INFO] There is 1 error reported by Checkstyle 6.18 with /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/src/main/resources/checkstyle-config-studio.xml ruleset.
[ERROR] src/main/java/edu/studio/sample/ConsoleApp.java:[0] (misc) NewlineAtEndOfFile: File does not end with a newline.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE

### What is the difference?
All builds were successful except for checkstyle:check with true. 
Checkstyle:checkstyle with true produced a violation report in the target folder. 

### Where are the results stored?
The results are stored in the target folder

# Part 2. Maven Site
### In what sections of the pom.xml do you see this customization?
This is what I added to the pom.xml file
*<reporting>
* <plugins> 
* 	<plugin>
* 	      <groupId>org.apache.maven.plugins</groupId>
* 	        <artifactId>maven-project-info-reports-plugin</artifactId>
* 	        <version>2.7</version>
* 	 </plugin>
* 	 
*        <plugin>
*         <groupId>org.apache.maven.plugins</groupId>
*         <artifactId>maven-checkstyle-plugin</artifactId>
*         <version>3.0.0</version>
* 		<reportSets>
* 			<reportSet>
* 				<reports>
* 				  <report>checkstyle</report>
* 				</reports>
* 			</reportSet>
* 		</reportSets>
*       </plugin>
* </plugins>

* </reporting>

### Note the sections of the site
Project Information
About
Plugin Management
Distribution Management
Dependency Information
Source Repository
Mailing Lists
Issue Tracking
Continuous Integration
Project Plugins
Project License
Project Team
Project Summary
Dependencies
Project Reports
### Project Reports
Checkstyle Reports
edu/studio/sample/ConsoleApp.java
Severity	Category	Rule	Message	Line
 Error	misc	NewlineAtEndOfFile	File does not end with a newline.

# Part 3.
1. clean
[INFO] Building Strange 0.1.2-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ strange ---
[INFO] Deleting /Users/eliasjaghab/Desktop/Software Studio/strange/target
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

2. compile
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ strange ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory /Users/eliasjaghab/Desktop/Software Studio/strange/src/main/resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.7.0:compile (default-compile) @ strange ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 48 source files to /Users/eliasjaghab/Desktop/Software Studio/strange/target/classes
[INFO] /Users/eliasjaghab/Desktop/Software Studio/strange/src/main/java/org/redfx/strange/BlockGate.java: Some input files use unchecked or unsafe operations.
[INFO] /Users/eliasjaghab/Desktop/Software Studio/strange/src/main/java/org/redfx/strange/BlockGate.java: Recompile with -Xlint:unchecked for details.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

3. package
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/apache/maven/maven-archiver/2.3/maven-archiver-2.3.jar (18 kB at 66 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/apache/maven/maven-artifact/2.0.7/maven-artifact-2.0.7.jar (88 kB at 309 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/codehaus/plexus/plexus-archiver/1.0-alpha-9/plexus-archiver-1.0-alpha-9.jar (157 kB at 438 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/codehaus/plexus/plexus-io/1.0-alpha-1/plexus-io-1.0-alpha-1.jar (12 kB at 55 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/codehaus/plexus/plexus-utils/1.4.9/plexus-utils-1.4.9.jar (204 kB at 734 kB/s)
[INFO] Building jar: /Users/eliasjaghab/Desktop/Software Studio/strange/target/strange-0.1.2-SNAPSHOT.jar
[INFO] 
[INFO] --- maven-jar-plugin:2.2:test-jar (default) @ strange ---
[INFO] Building jar: /Users/eliasjaghab/Desktop/Software Studio/strange/target/strange-0.1.2-SNAPSHOT-tests.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

(there were other statements but it was too long)

4. verify

[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 239, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:2.2:jar (default-jar) @ strange ---
[INFO] 
[INFO] --- maven-jar-plugin:2.2:test-jar (default) @ strange ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
5. install

[INFO] Downloading from : https://artifactory.cchh.io/artifactory/repo/org/apache/maven/wagon/wagon-provider-api/1.0-beta-6/wagon-provider-api-1.0-beta-6.jar
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/apache/maven/resolver/maven-resolver-api/1.4.1/maven-resolver-api-1.4.1.jar (149 kB at 500 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/junit/junit/4.11/junit-4.11.jar (245 kB at 211 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/apache/maven/wagon/wagon-provider-api/1.0-beta-6/wagon-provider-api-1.0-beta-6.jar (53 kB at 253 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/org/beanshell/bsh/2.0b4/bsh-2.0b4.jar (282 kB at 240 kB/s)
[INFO] Downloaded from : https://artifactory.cchh.io/artifactory/repo/commons-codec/commons-codec/1.12/commons-codec-1.12.jar (340 kB at 275 kB/s)
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS

Notes:
I learned how to implement different phases of the build lifecycle in Maven. I also learned how to add plugins and dependencies to the pom file.







