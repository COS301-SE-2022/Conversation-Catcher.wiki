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
├── libs
│   ├── services 
│       ├── shell
│           ├── src
│               ├── feature
│                   ├── lib
│                       ├── api-shell-feature.module.ts // Used to export feature libraries, which will be accessed by files in the apps folder
│       ├── Service 1// Contains the service
│           ├── api // Provides access to the service
│           ├── repository // Repositories for database data 
│           ├── services // Implements the service
|       ├── Service 2
│   ├── client
│       ├── section-within-application
│           ├── Page1 // Indicate feature name
│           ├── Page2
```