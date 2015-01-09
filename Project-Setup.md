Requestor is a multi-module maven project. A basic understanding on the project structure is necessary to make it work correctly in your environment. 

Requirements
--
* [JDK7](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk7-downloads-1880260.html)
* [Maven](http://maven.apache.org/download.cgi)
* [Git](http://git-scm.com/)

Setting up the local repository
--
##### 1) Clone the repository
Using git, clone the project's repository to your local machine.
```shell
git clone https://github.com/reinert/requestor.git
```

##### 2) Install with maven
Maven handles all dependencies for us, so after cloning the repository you must run a maven install.
```shell
cd requestor
mvn install
```

After the maven installation finishes, you'll have your local repository completely installed, with all necessary dependencies downloaded. Now you can proceed to the IDE setup, if you use one.

Setting up the IDE
--
IDEs normally make our life easier when it comes to developing big softwares. Due to a classpath tricky existent in the Requestor project, your IDE may be confused when recognizing the requestor-showcase submodule.

First of all, import the project to your IDE as a maven project. If you don't know how to do this, check your IDE's documentation.

To get it working correctly you must set requestor-showcase's dependency on requestor-api to the generated jar, located in the requestor/requestor/core/requestor-api/target folder. Follow these steps: (the steps are for the IntelliJ IDEA IDE but it should be similar to any other)

1. Open requestor-showcase module settings (click over it and press F4)
2. Go to "Dependencies" tab
3. *Remove requestor-api dependency*
4. At the upper right, click in the green plus icon to *add a new dependency*
5. Choose the option "*jar or folder*"
6. Go to the `requestor/requestor/core/requestor-api/target` directory and *select the requestor-api-{version}.jar*

Now your project is correctly set up and you can proceed to [run the showcase](Run-Showcase).
