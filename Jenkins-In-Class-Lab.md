I was initially not able to get the build to work because I had to make the Github Repo public. The other problem that I ran into was that my work computer has a different version of Java than Eclipse. I had this same issue in running the c2c jar file. To fix this, I ran the jar file from the Eclipse terminal. 
<img width="1280" alt="Screen Shot 2022-04-19 at 5 30 41 PM" src="https://user-images.githubusercontent.com/55901654/164105161-c52797e9-1fb5-46b3-bfa8-6f4bc1f97f17.png">
 
This is the console output: We noted that this process was quick compared to Ms O's. My output does not involve downloading packages.

Started by user Eli Jaghab
Running as SYSTEM
Building in workspace /Users/eliasjaghab/.jenkins/workspace/Demo
The recommended git tool is: 
* NONE
* using credential d15423d8-589c-4b58-8147-cd3901f96671
* Cloning the remote Git repository
* Cloning repository https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-EliJaghab.git
*  > git init /Users/eliasjaghab/.jenkins/workspace/Demo # timeout=10
* Fetching upstream changes from https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-EliJaghab.git
*  > git --version # timeout=10
*  > git --version # 'git version 2.24.3 (Apple Git-128)'
* using GIT_ASKPASS to set credentials 
*  > git fetch --tags --force --progress -- https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-EliJaghab.git +refs/heads/*:refs/remotes/origin/* # timeout=10
*  > git config remote.origin.url https://github.com/CSC8545-Spring2022-Org/maven-lab-csc8545-s22-EliJaghab.git # timeout=10
*  > git config --add remote.origin.fetch +refs/heads/*:refs/remotes/origin/* # timeout=10
* Avoid second fetch
*  > git rev-parse refs/remotes/origin/main^{commit} # timeout=10
* Checking out Revision ae4c81eaf906e4e0511641e036426b74d8a843d4 (refs/remotes/origin/main)
*  > git config core.sparsecheckout # timeout=10
*  > git checkout -f ae4c81eaf906e4e0511641e036426b74d8a843d4 # timeout=10
* Commit message: "Initial commit"
* First time build. Skipping changelog.
* Unpacking https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.8.5/apache-maven-3.8.5-bin.zip to /Users/eliasjaghab/.jenkins/tools/hudson.tasks.Maven_MavenInstallation/maven on Jenkins
* [Demo] $ /Users/eliasjaghab/.jenkins/tools/hudson.tasks.Maven_MavenInstallation/maven/bin/mvn clean verify
* [INFO] Scanning for projects...
* [INFO] 
* [INFO] ------------------------< edu.studio:maven-lab >------------------------
* [INFO] Building maven-lab 0.0.1-SNAPSHOT
* [INFO] --------------------------------[ jar ]---------------------------------
* [INFO] 
* [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
* [INFO] 
* [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
* [INFO] Using 'UTF-8' encoding to copy filtered resources.
* [INFO] skip non existing resourceDirectory /Users/eliasjaghab/.jenkins/workspace/Demo/src/main/resources
* [INFO] 
* [INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
* [INFO] Changes detected - recompiling the module!
* [INFO] Compiling 1 source file to /Users/eliasjaghab/.jenkins/workspace/Demo/target/classes
* [INFO] 
* [INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-lab ---
* [INFO] Using 'UTF-8' encoding to copy filtered resources.
* [INFO] skip non existing resourceDirectory /Users/eliasjaghab/.jenkins/workspace/Demo/src/test/resources
* [INFO] 
* [INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-lab ---
* [INFO] Changes detected - recompiling the module!
* [INFO] Compiling 1 source file to /Users/eliasjaghab/.jenkins/workspace/Demo/target/test-classes
* [INFO] 
* [INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ maven-lab ---
* [INFO] 
* [INFO] -------------------------------------------------------
* [INFO]  T E S T S
* [INFO] -------------------------------------------------------
* [INFO] Running edu.studio.sample.SampleTest
* [INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 s - in edu.studio.sample.SampleTest
* [INFO] 
* [INFO] Results:
* [INFO] 
* [INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
* [INFO] 
* [INFO] 
* [INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ maven-lab ---
* [INFO] Building jar: /Users/eliasjaghab/.jenkins/workspace/Demo/target/maven-lab-0.0.1-SNAPSHOT.jar
* [INFO] 
* [INFO] --- maven-assembly-plugin:3.2.0:single (default) @ maven-lab ---
* [INFO] Building jar: /Users/eliasjaghab/.jenkins/workspace/Demo/target/maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar
* [INFO] 
* [INFO] --- maven-failsafe-plugin:2.22.2:integration-test (default) @ maven-lab ---
* [INFO] 
* [INFO] --- maven-failsafe-plugin:2.22.2:verify (default) @ maven-lab ---
* [INFO] ------------------------------------------------------------------------
* [INFO] BUILD SUCCESS
* [INFO] ------------------------------------------------------------------------
* [INFO] Total time:  4.320 s
* [INFO] Finished at: 2022-04-12T18:57:24-04:00
* [INFO] ------------------------------------------------------------------------
* Finished: SUCCESS
