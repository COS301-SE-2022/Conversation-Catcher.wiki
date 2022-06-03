## Overview of architecture
![image](https://user-images.githubusercontent.com/93422607/171834586-7d7ad3bc-20f0-4af1-8278-4bde9140d63f.png)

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
### libs
```
├── libs
│   ├── services 
│       ├── shell // Used to export api's, which will be accessed by files in the apps folder
│       ├── AI Service //Contains a specific service
│           ├── api // Provides access to the service
│           ├── repository // Repositories for database data 
│           ├── services // Implements the service
|       ├── Other Service
│           ├── api // Provides access to the service
│           ├── repository // Repositories for database data 
│           ├── services // Implements the service
│   ├── client
│       ├── Page1 // uses api to get interact with services
│       ├── Page2
```