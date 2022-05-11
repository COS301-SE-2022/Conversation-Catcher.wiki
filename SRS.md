# 1. Introduction to Document 
## 1.1. Purpose of Product 
The conversation catcher is used to record a conversation and convert it into structured text that can be analysed to extract the main and important ideas of the conversation.
## 1.2. Scope of Product 
One specific use case would be to use the app to automatically take minutes of a meeting and record for example what was said in a development meeting.
## 1.3. Acronyms, Abbreviations, Definitions

## 1.4. References 

## 1.5. Outline of the Rest of the SRS

# 2. General Description of Product 
## 2.1. Context of Product 

## 2.2. Product Functions

## 2.3. Use Case Diagrams 

## 2.4. User Characteristics 

## 2.5. Constraints 
* The technology used should not have any constraints in terms of licences.
* The translation service should be loosely coupled in the system design so that it can easily be integrated into other platforms.
## 2.6. Assumptions and Dependencies

# 3. Specific Requirements 
## 3.1. External Interface Requirements 
### 3.1.1. User Interfaces  

### 3.1.2. Hardware Interfaces

### 3.1.3. Software Interfaces 

## 3.2. Functional Requirements
1. Users should be able to record a conversation over an application or at the very least upload a recording thereof to be converted to text.
The text should then be made available in a readable format such as a pdf.
2. The user should then have the option to save the text on the application or on the device but have them visible on the application for easy access.
Users can then share the conversation with each other so that they both have access to it.
3. Some text analysis functions on the conversation would be extremely helpful such as indicating the tone by using sentiment analysis etc.
4. Searching your whole library for a specific idea should be the final feature, the algorithm should then look for closely related ideas and topics within every recorded conversation and display the results in a way easy to consume since you only want a specific idea you don’t want to read hundreds of conversations.
5. The system can then also give a summary of the meeting or conversation and highlight the most important points by making use of natural language processing combined with other technologies or algorithms.
## 3.3. Performance/Quality Requirements
* The project must be scalable. 
* The project must be secure. 
* The project must be reliable.
* The project must be compatible with IOS and Android
* The project must have a loosely coupled service layer
## 3.4. Class Diagram/Domain Model
![Conversation Catcher Class Diagram](https://user-images.githubusercontent.com/93278847/167840195-9a9ce77a-c499-45a3-97c1-7e7c0090a325.png)
## 3.5. Subsystems
* Client
    * UI
        * Authentication
            * Login
            * Signup
        * Home
            * Record
            * Settings
        * PDF Page
    * Recorder System
* Server
    * PDF Manager
        * PDF Converter
    * Processor (Loosely Coupled)
        * Speech to Text
        * Summarizer
    * Database Manager
    * Searcher
## 3.6. Traceability Matrix

# 4. Appendices