# Introduction
The design and implementation phase of the Simple Banking App with Spring Boot and Vaadin will involve creating a detailed design of the application and writing the code to bring that design to life. This phase will build upon the requirements defined in the previous phase to create a fully functional application.

# Architecture:
The architecture of the application will be based on the Model-View-Presenter (MVP) pattern, which separates the application into three distinct components: the model, the view, and the presenter. The model will represent the data and business logic of the application, the view will present the user interface, and the presenter will handle user interactions.

## Data Model
The data model will be designed to store information about users, transactions, and credit cards. The model will be implemented using a PostgreSQL database management system and will use the Java Persistence API (JPA) to interact with the database.

### Entity Relationship Model

![ER](https://user-images.githubusercontent.com/64661015/215890721-c415bf5f-de07-4e07-8fbb-7435a7f462fa.svg =500x)

## Backend
The backend of the application will be built using Spring Boot, a popular Java-based framework for building microservices. The backend will handle all the business logic and data access and provide a REST API for integration with other systems.

## User Interface
The user interface will be built with Vaadin, a Java-based web application framework. The interface will be designed to be user-friendly and accessible, and will allow users to perform all the necessary transactions and manage their credit card.

## Testing
Unit tests will be written using JUnit 5, a popular testing framework for Java applications, and Mockito, a mocking framework for unit testing. These tests will be used to validate the functionality of the application and ensure that it behaves as expected.

## Deployment
The Simple Banking App with Spring Boot and Vaadin will be deployed on Amazon Web Services (AWS) Beanstalk, a fully managed platform for deploying, running, and scaling web applications. Beanstalk will handle all the operational aspects of the deployment, including server provisioning, load balancing, and automatic scaling, allowing the application to be deployed and running quickly and easily.




