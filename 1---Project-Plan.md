# Introduction
This project was originally a team effort to develop a web application using Spring Boot and Vaadin. However, due to unforeseen circumstances, 4 out of 5 team members had to leave the project, leaving just one person to complete the task. The original project plan was discarded, and the timeline was shortened to 3 weeks.

# Plan

## Objective

To build a web-based banking application that allows users to perform basic transactions and credit card functionality.

Timeline: 3 weeks

## Approach

The project will be developed using 4 main phases. In the beginning the outline and general requirements will be specified. However the details and specific functionalities of the app will be developed iteratively so that they can be shipped one after another. Each functionality will be developed by the following phases.

1. Requirement Analysis

Gather and analyze the requirements for the application.
Identify the functional and non-functional requirements.
Create a detailed functional specification document.

2. Design and Implementation

Design the overall architecture and the user interface of the application.
Implement the core functionality, including user authentication, transactions, credit card functionality, and administrative tools.
Use Spring Boot for the backend and Vaadin for the frontend.
Consider implementing a REST API for integration with other systems.

3. Tests

Write and execute unit tests for each functional component of the application.
Ensure all tests are thorough and cover all edge cases.
Use Spring Boot's built-in support for testing.

4. (Possible) deployment

Deploy the application on a web server.
Ensure the deployment process is automated and can be easily repeated.
Configure security settings, such as SSL certificates, to ensure the application is secure.
Perform stress testing and performance optimization to ensure the application can handle high traffic.

## Implementation steps

1. Login (2 days)

Implement a secure login system for users to access the application.
Utilize Vaadin for a user-friendly interface.

2. Database Connection (1 day)

Connect to a database to store user information and transaction history.
Consider using Spring Boot's built-in support for data access.

3. Registration (1 day)

Allow users to create a new account.
Store new user information in the database.
Implement email verification for added security.

4. Basic Transactions (2 days)

Implement functionality for users to deposit, withdraw, and transfer funds.
Ensure all transactions are recorded in the database.
Implement real-time updates for transaction history.

5. Credit Card Functionality (2 days)

Implement basic credit card functionality, including payment processing and monthly statement generation.
Allow users to add multiple credit cards to their account.

6. REST API (2 days)

Create a REST API to allow other systems to interact with the banking application.
Ensure the API is secure and follows industry standards.

7. Admin Interface (2 day)

Create an interface for administrators to manage users and transactions.
Implement permissions for different levels of access.

Parallel Task: Unit Tests (1 day)

Write unit tests for each functional component of the application to ensure correct functionality.
Utilize Spring Boot's built-in support for testing.
Focus on testing the most complex parts of the application to ensure stability and reliability.


# Tools
* IntelliJ
* Apache Maven
* Vaadin
* Lucidchart
* PostgreSQL
* Github (actions)
* Amazon Beanstalk