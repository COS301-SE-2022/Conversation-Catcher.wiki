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
The users of the system are people who wish to convert a recording to a pdf. One specific use case would be to use the app to automatically take minutes of a meeting and record for example what was said in a development meeting. Another would be a student who records their online lecture and uses the app to convert what was said to a pdf that they can then use to make notes based on the lecture.
## 2.5. Constraints 
* The technology used should not have any constraints in terms of licences.
* The translation service should be loosely coupled with system design so that it can easily be integrated into other platforms.
## 2.6. Assumptions and Dependencies

# 3. Specific Requirements 
## 3.1. External Interface Requirements 
### 3.1.1. User Interfaces  

### 3.1.2. Hardware Interfaces

### 3.1.3. Software Interfaces 

## 3.2. Functional Requirements
1. Users should be able to record a conversation over an application or upload a recording that the app then converts the audio to text.
2. The text that the app creates needs to be in a readable format such as a pdf.
3. The user should have the option to save the text on the application or on the device.
4. The text must be visible on the application for easy access.
6. The test generated should be able to be removed.
7. Users can then share the conversation with each other so that they both have access to it.
8. Some text analysis functions on the conversation would be extremely helpful such as indicating the tone by using sentiment analysis etc.
9. Users should be able to search their whole library for a specific idea, the algorithm should then look for closely related ideas and topics within every recorded conversation and display the results in a way easy to consume.
10. The system should then give a summary of the meeting or conversation and highlight the most important points by making use of natural language processing combined with other technologies or algorithms.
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