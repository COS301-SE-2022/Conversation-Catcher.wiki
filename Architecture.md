Overview of the architecture used for the project:
```
├── apps
│   ├── api 
│       ├── src
│           ├── app
|               ├── app.module.ts // API related features will be imported here
│           ├── assets
│           ├── environments
│   ├── client 
│       ├── src
│           ├── app
|               ├── app.module.ts // Client related features will be imported here
│           ├── assets
│           ├── environments
│   ├── client-e2e // end-to-end testing
```
```
├── libs
│   ├── api 
│       ├── shell
│           ├── src
│               ├── feature
│                   ├── lib
│                       ├── api-shell-feature.module.ts // Used to export feature libraries, which will be accessed by files in the apps folder
│       ├── example-section // Section within the application ex. Registration which encapsulated both Login and Signup Features
│           ├── api 
│               ├── feature-name
│                   ├── api
│                       ├── feature
│                           ├── src
│                               ├── lib
│                                   ├── feature-name.spec.ts // Feature related testing
│                                   ├── feature-name.controller.ts // Feature related API endpoints go here
│                                   ├── feature-name.module.ts // Used to import controller and export library
│                       ├── shared // For libraries that might be reused by other developers (can go on any level that you feel makes sense)
│           ├── repository // Repositories for database data 
│               ├── data-access
│                   ├── src
│                       ├── lib
│                           ├── data-access.spec.ts // Data access related testing
│                           ├── data-access.ts // Data access logic goes here
│               ├── shared // For libraries that might be reused by other developers
│           ├── services // Responsible for data access and retrieval, also responsible for business logic 
│               ├── feature
│                   ├── src
│                       ├── lib // Service Architecture File Structure Section
│                           ├── commands
│                           ├── queries
│                           ├── events
│                           ├── models
│                           ├── interfaces
│                           ├── name.service.ts // Responsible for executing the Commands and Queries
│               ├── shared // For libraries that might be reused by other developers
│   ├── client
│       ├── section-within-application
│           ├── feature-related-to-section // Indicate feature name
│               ├── src
│                   ├── lib
│                       ├── feature.component.scss
│                       ├── feature.component.spec.ts
│                       ├── feature.component.ts
│                       ├── feature.component.html
│                       ├── feature.module.ts
│                       ├── feature-routing.module.ts
```