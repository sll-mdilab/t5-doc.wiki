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

Check out (clone) the project with git:

    git clone git@github.com:ihe-labb/t5.git

## Import the project into Eclipse
* In Eclipse, click _File -> Import_ and select _Gradle -> Gradle project_
* Point out the directory which you cloned before using git (most likely called _t5_).
* Select _t5_ in the list and click _Build model_.
* In order to download all dependencies, right click on the project in package explorer and choose _Gradle - > Refresh All_

## Building
The program can be built in two ways:

1. Automatically by Eclipse (this is by default done every time the java files are modified). Mostly sufficient during development.

2. Using gradle. Run "./gradlew build" on the command-line (note that its "gradlew" instead of just "gradle" because we are using the gradle wrapper (see [this](http://www.gradle.org/docs/current/userguide/gradle_wrapper.html)) which is checked into the repository) or right click on the project in Eclipse and select _Run as - > Gradle build_ and write "build". 

## Testing
### Manual testing
One way to do manual testing is to use [HAPI Test panel](http://hl7api.sourceforge.net/hapi-testpanel./install.html)
### Unit testing
### Integration testing