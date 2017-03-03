# Introduction

It is a personal project to develop a solution on the logistics world using my experience (and the experience of the others developers). The goal is create and run a web application that can simulate different real scenarios on the logistic industry and how it work (emulating the peripheral components).


# Architecture

## Description
* The solution is a server-client web application using HTML5, IIS web services, and Hibernate and SQL to data access. 

## Diagram

![](https://raw.githubusercontent.com/Alexisrk/WarehouseManagementSystem/master/Untitled%20Diagram.png)

### Server side
* Dao layer: It is the ORM to handle the data on the DB.
* Communication layer: This is the responsable to connect the application with the other systems using TCP/IP telegrams.
* Core modules: They are the basic logistic modules to operate materials on a yard.
* Custom modules: In this section are the custom specifications of the yard management.
* Presentation: This is a layer to process the data to sending on the client side.

### Client side
* The is a MVC web application using JQuery, Boostrap, Angular and SignalR.
 