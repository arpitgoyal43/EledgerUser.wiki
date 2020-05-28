# Prerequisites

You are going to need :
* Knowledge of Java
* [Building SpringBoot Maven Project ](https://www.javatpoint.com/spring-maven-project)
* SQL commands
* [SpringToolSuite](https://spring.io/tools) (Eclipse based IDE used to develop spring applications)
* MariaDB for Database (We have used the [docker image of MariaDB](https://hub.docker.com/_/mariadb/) for this project.)


# Clone the project

To use this project, simply clone the project to your local directory. To clone this project, you can :

1. **Git** on your Command Line Interface or Terminal and clone this repository using the command -

    `git clone https://github.com/royforge/eledgerapi.git`

2. From Github.com, Clone or Download the project from GitHub. This is the [Project link](https://github.com/arpitgoyal43/EledgerUser/).

# Installing Required Softwares

* Spring Tool Suite is an IDE to develop Spring applications. It is an Eclipse-based development environment. It provides a ready-to-use environment to implement, run, deploy, and debug the application. It validates our application and provides quick fixes for the applications. Download it from here [Spring Tool Suite](http://www.sts-tool.eu/downloads/sts-tool)

* Postman is a collaboration platform for API development. Postman's features simplify each step of building an API and streamline collaboration so you can create better APIs—faster. This is an optional tool. Download it from here [Postman](https://www.postman.com/downloads/)

* Java 13 is used. The Java JDK 13 is a development environment for building applications, and components using the Java programming language.Download [Java 13](https://www.oracle.com/java/technologies/javase-jdk13-downloads.html) from here. You can [Setup Java 13 Environment Variable](https://www.youtube.com/watch?v=dUqfhoss8MI) from here.


# Run the project
* After Complete Database setup you can start from here.
* Now import the project you clone from GitHub by cliking on `file` on top left corner and then `Open Project from File System` and then select the project folder `UserManagement`.

    ![Import project image](https://github.com/arpitgoyal43/EledgerUser/blob/mail-signup/wiki-images/import%20project.PNG)

* Open the Spring Tool Suite IDE. Now right click on the `EledgerUser` project then click on `Run as` and then again click on `Spring Boot App`. Now your spring boot application will start on port 8081.

     `URL: http://localhost:8081`

     This the base url for all APIs.

     ![user management image](https://github.com/arpitgoyal43/EledgerUser/blob/mail-signup/wiki-images/usermanagement.PNG)
* This Project also contain Swagger UI. Swagger UI allows anyone — be it your development team or your end consumers — to visualize and interact with the API’s resources without having any of the implementation logic in place. It’s automatically generated from your OpenAPI (formerly known as Swagger) Specification, with the visual documentation making it easy for back end implementation and client side consumption.

     `Swagger UI URL: http://localhost:8081/swagger-ui.html#/`
      
     ![Swagger UI image](https://github.com/arpitgoyal43/EledgerUser/blob/mail-signup/wiki-images/swagger%20user%20management.PNG)

# Build Your Project
* If your Spring boot Application started successfully, then you can build a jar file of your project to use it in docker container and deliver your APIs to the [Eledger UI](https://github.com/royforge/eledgerui). 
* To start building your project you have to click right on your project and select `Run As` and then click on `Maven clean Install` to build the project.
* Or you can run simply run a command from Command Prompt 
    
    `> mvn clean install`
* After above step, EledgerUser Project should show `Success` message.
* Now your .jar file is created successfully inside `target/`.

  ![userManagement Jar](https://github.com/arpitgoyal43/EledgerUser/blob/mail-signup/wiki-images/target.PNG)

   Now you are ready to use the user management APIs. You can also see all the APIs in detail in [Restful APIs](https://github.com/arpitgoyal43/EledgerUser/wiki/Lender-Controller-APIs) section.