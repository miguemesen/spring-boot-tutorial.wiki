## Step 1
Head to [Spring Initializr](https://start.spring.io/)

![](https://raw.githubusercontent.com/miguemesen/spring-boot-tutorial/main/images/Spring_Logo.png)


## Step 2
Select Maven project, Java language and a spring version.

![](https://raw.githubusercontent.com/miguemesen/spring-boot-tutorial/main/images/Maven_Lang_Vers.png)


## Step 3
Add your metadata, select Jar packaging and the Java version you want.

![](https://raw.githubusercontent.com/miguemesen/spring-boot-tutorial/main/images/Metadata.png)


## Step 4
Add dependencies to your project. In this case I added Spring Web, Spring Data JPA and PostgreSQL Driver.

![](https://raw.githubusercontent.com/miguemesen/spring-boot-tutorial/main/images/dependencies.png)


## Step 5
Generate the project

![](https://raw.githubusercontent.com/miguemesen/spring-boot-tutorial/main/images/generate.png)


## Step 6
To test if everything is ok, go to the pom.xml inside the generated project and comment the dependency below

![](https://raw.githubusercontent.com/miguemesen/spring-boot-tutorial/main/images/dependency_comment.png)

Then head to your application and run main.