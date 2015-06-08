# Development environment

## Required software
* Java Development Kit
* Eclipse IDE
 * Gradle plugin
* git

## Java

Install the Java Development Kit for Java 8.

## Eclipse
Install the Eclipse IDE from [the official site](https://eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr1).

## Gradle

Gradle is a build system which also manages dependencies and downloads them automatically (mainly as jar-files). There is a gradle plugin which integrates it with the Eclipse IDE. 

It can be installed inside of eclipse by going to _Help -> Install new software_ and adding the update site 

    http://dist.springsource.com/release/TOOLS/gradle
From the list, install _Gradle IDE_.

## Git
We use git for source revision control and our repositories are stored on github. 

Download the git command line tools from [git-scm](http://git-scm.com/)

Set up authentication to your github account, SSH is preferred: See [Generating SSH keys](https://help.github.com/articles/generating-ssh-keys/)

## Projects
T5 currently consists of 5 separate projects in 4 separate repositories .

* t5 - The main t5 component which acts as an IHE Device Observation Consumer.
* t5-fhir - A web application that speaks HL7 FHIR.
* t5-commons - Contains classes that are used by both t5 and t5-fhir.
* dor-driver - Simulates a medical device speaking HL7, acts as an IHE Device Observation Reporter.
* t5-pid-xref-manager - Patient identification cross reference with devices

It's important that these projects are checked out into the same parent folder.

Check out (clone) each project with git:

    git clone git@github.com:ihe-labb/t5-commons.git
    git clone git@github.com:ihe-labb/t5.git
    git clone git@github.com:ihe-labb/t5-fhir.git
    git clone git@github.com:ihe-labb/dor-driver.git
    git clone git@github.com:ihe-labb/t5-pid-xref-manager.git

## Import a project into Eclipse
Note that you should build _t5-commons_ before _t5_ and _t5-fhir_.

* In Eclipse, click _File -> Import_ and select _Gradle -> Gradle project_
* Point out the directory which you cloned before using git .
* Select _project_name_ in the list and click _Build model_.
* In order to download all dependencies, right click on the project in package explorer and choose _Gradle - > Refresh All_
* For _t5-commons_, you should do also the following to create a jar file for the other projects to use:
    * Right click on the project in package explorer and choose _Run as - > Gradle build..._ and exectue tasks `build` and `uploadArchives`. This will create another directory called t5-repo and place a jar file there).
* If changes are made to _t5-commons_, _t5_ and _t5-fhir_ projects should be refreshed with _Gradle - > Refresh all_ from the package explorer menu.

## Building


These projects should all be 

The program can be built in two ways:

1. Automatically by Eclipse (this is by default done every time the java files are modified). Mostly sufficient during development.

2. Using gradle. Run "./gradlew build" on the command-line (note that its "gradlew" instead of just "gradle" because we are using the gradle wrapper (see [this](http://www.gradle.org/docs/current/userguide/gradle_wrapper.html)) which is checked into the repository) or right click on the project in Eclipse and select _Run as - > Gradle build_ and write "build". 

## Testing
### Manual testing
One way to do manual testing is to use [HAPI Test panel](http://hl7api.sourceforge.net/hapi-testpanel./install.html)
### Unit testing
Unit tests are located under the *.test-package under the test source folder. Right click on the package in eclipse an choose _Run As -> JUnit Test_ . Unit tests can also be run with gradle using the _build_ or _test_ tasks.
### Integration testing