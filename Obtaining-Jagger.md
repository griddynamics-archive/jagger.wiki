# Obtaining Jagger

We recommend to use [Maven archetype](https://github.com/griddynamics/jagger/wiki/Getting-Started) for Jagger installation. Other options are listed below

## Available distributions:

* [Jagger distribution](https://nexus.griddynamics.net/nexus/content/repositories/jagger-releases/com/griddynamics/jagger/jagger-distribution/)
* [Jagger Web Client](https://nexus.griddynamics.net/nexus/content/repositories/jagger-releases/com/griddynamics/jagger/webclient/)
* [Jagger Jenkins Plug-in](https://nexus.griddynamics.net/nexus/content/repositories/jagger-releases/com/griddynamics/jagger/jagger-jenkins-plugin/)

## Building from Sources
If you are going to customize or extend Jagger beyond standard configuration tweaks you should deal with its sources. It's easy to checkout and build the project:

### Checkout Jagger
Make sure that git client, Maven 2, and Oracle JDK 1.6 are installed.
Create your Jagger home directory (a directory where code base will be downloaded to) and set it as an active directory:
    ```bash
    mkdir JAGGER_HOME
    cd JAGGER_HOME
    ```
Checkout code using the following command: 
    ```bash
    git clone git@github.com:griddynamics/jagger.git
    ```
### Build Jagger
    ```bash
    cd JAGGER_HOME/
    mvn clean install
    ```
After that check `JAGGER_HOME/distribution/target/jagger-distribution-$VERSION$-full.zip` is available.