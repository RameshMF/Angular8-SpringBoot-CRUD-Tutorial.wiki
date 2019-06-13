In this tutorial, we will learn how to create a simple Hello World Angular 8 App development.

We will create a simple RESTful web service with below endpoint:
```
http://localhost:8080/hello-world/api/v1/greeting
```
This REST API returns below JSON:
```
{"id":11,"content":"Hello, World!"}
```
We will create a step by step Angular 8 Application to consume this web service.

# REST API using Spring Boot
I have already created a step by step tutorial to develop simple RESTFul web service application using Spring Boot.
You can refer at https://www.javaguides.net/2019/04/spring-boot-2-hello-world-example.html

Make sure that you have developed Spring boot REST API application using the above tutorial and run it on  http://localhost:8080/.

# Angular 8 App Development 
Let's develop a step by step Web Application using Angular 8 which consume above CRUD rest APIs.

I assume that you have installed Node.js. Now, we need to check the Node.js and NPM versions. Open the terminal or Node command line then type this commands.
```
C:\Angular>node -v
v10.15.3

C:\Angular>npm -v
6.9.0
```
# Install the latest version of Angular CLI
To install or update Angular 7 CLI, type this command in the Terminal or Node Command Line.
```
npm install -g @angular/cli
```
Now, let's check the latest version of Angular CLI:
```
C:\angular>ng --version

     _                      _                 ____ _     ___
    / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
   / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | |
  / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | |
 /_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
                |___/


Angular CLI: 8.0.1
Node: 10.15.3
OS: win32 x64
Angular:
...

Package                      Version
------------------------------------------------------
@angular-devkit/architect    0.800.1
@angular-devkit/core         8.0.1
@angular-devkit/schematics   8.0.1
@schematics/angular          8.0.1
@schematics/update           0.800.1
rxjs                         6.4.0
```
# Create Angular 8 Application using Angular CLI
The Angular CLI is a command-line interface tool that you use to initialize, develop, scaffold, and maintain Angular applications. 

If you are new to Angular CLI then check out official documentation at https://cli.angular.io.

Let's use below command to generate an Angular 8 Client application. We name this project as "angular8-springboot-client".
```
ng new angular8-helloworld-example-tutorial
```