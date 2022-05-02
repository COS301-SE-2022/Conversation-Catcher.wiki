## Overview of architecture
## High level overview of folder structure
```
├── apps
├── libs
```
### apps folder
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
### libs option 1
```
├── libs
│   ├── services 
│       ├── shell
│           ├── src
│               ├── feature
│                   ├── lib
│                       ├── api-shell.module.ts // Used to export api's, which will be accessed by files in the apps folder
│       ├── AI Service //Contains a specific service
│           ├── api // Provides access to the service
│           ├── repository // Repositories for database data 
│           ├── services // Implements the service
|       ├── Other Service
│   ├── client
│       ├── Page1 // uses api to get interact with services
│       ├── Page2
```
### libs option 2
```
├── libs
│   ├── services 
│       ├── shell
│           ├── src
│               ├── feature
│                   ├── lib
│                       ├── api-shell.module.ts // Used to export api's, which will be accessed by files in the apps folder
│       ├── AI Service //Contains a specific service
│           ├── api // Provides access to the service
│           ├── repository // Repositories for database data 
│           ├── services // Implements the service
|       ├── Other Service
│   ├── client
│       ├── Page1 // uses api to get interact with services
│       ├── Page2
```