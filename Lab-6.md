Part 1.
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

Part 2. Maven Site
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

Part 3.







