## Frontend
* React Native:
    * Description:
        * React Native is mobile development JavaScript framework designed with efficiency as a major concern. It is based on the React framework.
    * Advantages:
        * React Native is designed to use native components from IOS and Android, making it more responsive and usable.
        * React Native allows for modular code design, allowing it to work well as the view component of the MVC design pattern and be scalable.
        * Reliability is integrated within React Native's design, allowing for better control over how the system performs.
    * Disadvantages:
        * Due to React Native being a newer framework, based on JavaScript and is open source, security can be difficult to implement.
        * React Native does not handle large or complex computations well, due to it being based on JavaScript. This may cause performance bottlenecks.
    * How it fits with the system:
        * This framework allows for a responsive and usable UI.
        * Development is quick compared to other frameworks, meaning it integrates well with the Agile approach that we are following. 
        * It covers the usability, scalability and reliability quality requirements of our system.
        * This framework can fit well as the View component in the model View Controller design pattern.
        * The disadvantages of this framework are not relevant to this system as security is not a quality requirement and most complex computation will occur on the server.
* Vue Native:
    * Description:
        * Vue is a progressive JavaScript framework used for the development of user interfaces. Vue Native is a framework based on Vue that allows for native application development for Android and IOS.
    * Advantages:
        * Vue Native is reactive, allowing for more usability.
        * Vue Native is designed to use the Model View Controller architectural pattern, which allows it to integrate well with this project's UI.
    * Disadvantages:
        * Vue Native is a newer framework and so lacks the support and resources of other more established frameworks.
        * It is more difficult to customize components using Vue Native compared to other frameworks.
    * How it fits with the system:
        * This framework is usable for the development of the UI using MVC
        * However, the lack of support and lack of resources make development with Vue Native slow.
* Angular:
    * Description:
        * Angular is an open source front-end framework for JavaScript. It is one of the most widely used frameworks. 
    * Advantages:
        * Angular was designed using Model View Controller, which is also being used in our UI.
        * Angular allows for dynamic content generation which makes the UI more usable and enhances scalability.
    * Disadvantages:
        * Angular has performance issues when applications are large and complex, causing lag during transitions.
    * How it fits with the system:
        * This framework works well with the Model View Controller design pattern that is being used in the frontend
        * However, the performance issues conflict with the usability quality requirement of our system.
## Api
* GraphQL:
    * Description:
      * GraphQL is a query language. It provides a query in the form of a string that is sent to a server. The server interprets the query and then returns the result in the form of JSON format to the client.
    * Advantages:
      * GraphQL is faster, it is way faster than other communication APIs because it facilitates you to cut down your request query by choosing only the specific fields you want to query.
      * No over-fetching and under-fetching problems, GraphQL solves this problem by fetching only the exact and specific data in a single request.
      * GraphQL follows a hierarchical structure where relationships between objects are defined in a graphical structure.
      * When we request GraphQL queries to the server, the server returns the response in a simple, secure, and predictable shape. So, it facilitates you to write a specific query according to your requirement. This makes GraphQL really easy to learn and use.
      * Arbitrary functions back GraphQL fields on the servers. They do not dictate or provide any backing storage. Instead, GraphQL takes advantage of your existing code.
      * The latest version is not required, in GraphQL, the result set or returned data is very specific according to the client's query, so; it is very simple and easy for the server to generalize it. When we add new product features or additional fields to the server, they don't affect the existing clients. 
    * Disadvantages:
      * GraphQL Rate Limiting - In REST API, you can simply specify that we allow only this amount of requests in one day, but in GraphQL, it is difficult to specify this type of statement.
      * GraphQL Caching - In GraphQL, caching is very complex because each query can be different, even though it operates on the same entity. But most of the libraries built on top of GraphQL offer an efficient caching mechanism.
      * GraphQL Query Complexity - There must be a mechanism like maximum query depths, query complexity weighting, avoiding recursion, or persistent queries to stop inefficient requests from the client-side.
    * How it fits with the system:
* REST:
    * Description:
      * REST stands for Representational State Transfer. REST is designed for especially working with components such as files, objects, media components on a particular hardware device. Web service defined on principles of REST and can be defined as a RESTful web service. RESTful web service can use normal POST, DELETE, PUT, and HTTP verbs of GET for working with required components.
    * Advantages:
      * Due to scalability, the protocol stands out when compared to other APIs. The reason is due to the server and client separation.
      * Because of its flexibility and portability. With REST essential data is covered in one request not ending at this but also easier to shift the data from one server to another one. It gives access to modifications to the database at any time.
      * The separation of server and client made it easy for the protocol to work on various development projects independently. It is adaptable to various working syntax and platforms and brings opportunities to work on various projects.
      * The high load can be managed with the help out of the HTTP proxy server & cache.
      * Use standard HTTP procedure call-outs to retrieve data and requests.
    * Disadvantages:
      * Lack of state: most web applications require stateful mechanisms. Suppose you purchase a website which has a mechanism to have a shopping cart. It is required to know the number of items in the shopping cart before the actual purchase is made. This burden of maintaining the state lies on the client, which makes the client application heavy and difficult to maintain.
      * Last of security: REST doesn't impose security such as SOAP. That is the reason REST is appropriate for public URLs, but it is not good for confidential data passage between client and server. 
    * How it fits with the system:
* SOAP:
    * Description:
    * Advantages:
    * Disadvantages:
    * How it fits with the system:
## Backend
* NestJS: 
    * Description:
        * Nestjs is a progressive Node.js framework for building efficient, reliable and scalable server-side applications by making use of design patterns.
    * Advantages:
        * The modular structure of nestjs facilitates scalability which is one of our quality requirements. 
        * Testing is simplified because nestjs supports features such as DI containers and modules.
        * Nestjs also allows for the creation of extensible, loosely coupled units which will make implementing the service oriented architecture easier.
        * The team has worked with nestjs in the past.
    * Disadvantages:
        * Does not have good support for machine learning.
    * How it fits with the system:
        * The Nestjs framework will help solve our core quality requirements.
        * The level of abstraction of nestjs is too generic to efficiently implement microservices, but works better with service oriented architecture which fits our outlined architecture choices.
* Python:
    * Description:
        * Python is an open source programming language that focusses on code readability. It provides access to frameworks like Django to make web development easier.
    * Advantages:
        * Easy to learn (Readable)
        * Good support for Artificial Intelligence which makes the implementation of ML units easier when compared to other languages
        * Flexible

    * Disadvantages:
        * Slow at runtime
        * Not great for mobile application development
        * High memory consumption
        * Threading issues
    * How it fits with the system:
    *
* .NET: 
    * Description:
        * .NET is a free, cross-platform, open source developer platform for building many different types of applications.
    * Advantages:
        * Mobile Friendly
        * Works well with SOA
        * Easy maintenance because of modular design which will help the team achieve the quality requirement of reliability.
        * Has horizontal scalability
    * Disadvantages:
        * Difficult to transition to dotnet
        * Memory leaks
        * Licensing cost
    * How it fits with the system:
## Database
* MongoDB:
    * Description:
    * Advantages:
    * Disadvantages:
    * How it fits with the system:
* PostgreSQL:
    * Description:
    * Advantages:
    * Disadvantages:
    * How it fits with the system:
* 
## Hosting
* Azure:
    * Description:
    * Advantages:
    * Disadvantages:
    * How it fits with the system:
* AWS:
    * Description:
    * Advantages:
    * Disadvantages:
    * How it fits with the system:
* Google Cloud:
    * Description:
    * Advantages:
    * Disadvantages:
    * How it fits with the system:
