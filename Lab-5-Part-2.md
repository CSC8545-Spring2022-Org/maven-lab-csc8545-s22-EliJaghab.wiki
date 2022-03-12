## * 2. Maven Clean Log:
* [INFO] Scanning for projects...
* [INFO] 
* [INFO] ------------------------< edu.studio:maven-lab >------------------------
* [INFO] Building maven-lab 0.0.1-SNAPSHOT
* [INFO] --------------------------------[ jar ]---------------------------------
* [INFO] 
* [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
* [INFO] Deleting /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/target
* [INFO] ------------------------------------------------------------------------
* [INFO] BUILD SUCCESS
* [INFO] ------------------------------------------------------------------------
* [INFO] Total time:  0.253 s
* [INFO] Finished at: 2022-03-08T20:35:52-05:00
* [INFO] ------------------------------------------------------------------------
# Question 3
3a. Build successful? Yes
3b. Path to compiled code? /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/target/classes
3c. There is one compiled source class and no compiled test classes. This is expected
## * 3d. Clean compile Logs:
* [INFO] Scanning for projects...
* [INFO] 
* [INFO] ------------------------< edu.studio:maven-lab >------------------------
* [INFO] Building maven-lab 0.0.1-SNAPSHOT
* [INFO] --------------------------------[ jar ]---------------------------------
* [INFO] 
* [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
* [INFO] Deleting /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/target
* [INFO] 
* [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
* [INFO] Using 'UTF-8' encoding to copy filtered resources.
* [INFO] skip non existing resourceDirectory /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/src/main/resources
* [INFO] 
* [INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
* [INFO] Changes detected - recompiling the module!
* [INFO] Compiling 1 source file to /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/target/classes
* [INFO] ------------------------------------------------------------------------
* [INFO] BUILD SUCCESS
* [INFO] ------------------------------------------------------------------------
* [INFO] Total time:  0.966 s
* [INFO] Finished at: 2022-03-08T20:43:34-05:00
* [INFO] ------------------------------------------------------------------------
# Question 4
4. There are no classes in the classes folder or the test-class folder
# Question 5
5a. There are several new folders: generated-sources, maven-status, generated-test-sources, surface-reports
5b. The tests passed
5c. edu.studio.sample.SampleTest is the 1 test that was run
5d. Plugins: maven-resources-plugin:2.6
maven-compiler-plugin:3.1
maven-resources-plugin:2.6
maven-compiler-plugin:3.1
maven-surefire-plugin:2.22.2
# Question 6
6a. Building jar: /Users/eliasjaghab/Desktop/Software Studio/github-repos/maven-lab-csc8545-s22-EliJaghab/target/maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar
6b. maven-assembly-plugin:3.2.0
6c. This folder includes edu and META-inf with sub directories. The edu folder contains the ConsoleApp.class and the META-INF contains MANIFEST.MF and pom.properties and pom.xml. This is what I expected
# Question 7
7b. I receive the following error
Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.UnsupportedClassVersionError: edu/studio/sample/ConsoleApp has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:756)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
	at java.net.URLClassLoader.defineClass(URLClassLoader.java:473)
	at java.net.URLClassLoader.access$100(URLClassLoader.java:74)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:369)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:363)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:362)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:418)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:352)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:351)
	at sun.launcher.LauncherHelper.checkAndLoadMain(LauncherHelper.java:601)

I have reached out to Utsav to fix this and the solution was to use Eclipse's terminal to run the command. The resulting text is Hello Maven
# Question 8
8. In this lab, I learned how to build, clean and test a Maven project, what each of the commands performs and how it affects the file directory. 