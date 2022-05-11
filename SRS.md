# 1. Introduction to Document 
## 1.1. Purpose of Product 
The conversation catcher is used to record a conversation and convert it into structured text that can be analysed to extract the main and important ideas of the conversation.

## 1.2. Scope of Product 
One specific use case would be to use the app to automatically take minutes of a meeting and record for example what was said in a development meeting.
# 2. General Description of Product 

## 2.1. Context of Product 
Conversation catcher is a mobile app that can be used in corporate environments to automatically create minutes for any meeting. This app can also be used as a personal tool to record and summarise any conversation in a structured manner which allows a user to store the key ideas of important conversations.

## 2.2. Product Functions
The app allows users to record a conversation/meeting or upload a recording to the app. This recording will be translated and summarised in the app to produce a pdf that the user can view. This pdf can be downloaded and shared with other users. Additionally, an idea can be searched and all conversations where that idea was discussed will be included.

## 2.3. Use Case Diagrams 
* Use case diagram for Settings on the home page
> ![image](https://user-images.githubusercontent.com/93422607/167957141-5bcdfd69-177d-4ab0-8d8c-2ae49a385c46.png)
* Use case diagram for Record on the home page
> ![image](https://user-images.githubusercontent.com/93422607/167957379-a6246de3-4a97-4d14-b005-0057a91d2230.png)
* Use case diagram for the login page
> ![image](https://user-images.githubusercontent.com/93422607/167957495-fb4ee018-2047-4f0e-bbd1-4a2dd72b2344.png) 
* Use case diagram for the signup page
> ![image](https://user-images.githubusercontent.com/93422607/167957548-85b7a4b8-5032-414a-8967-57f27d6e6218.png) 
* Use case diagram for the view-all pdf page
> ![image](https://user-images.githubusercontent.com/93422607/167957579-fd98bc37-43f9-4e44-a6fc-7411d4560bf0.png) 

## 2.4. User Characteristics 
The users of the system are people who wish to convert a recording to a pdf. One specific use case would be to use the app to automatically take minutes of a meeting and record for example what was said in a development meeting. Another would be a student who records their online lecture and uses the app to convert what was said to a pdf that they can then use to make notes based on the lecture.

## 2.5. Constraints 
* The technology used should not have any constraints in terms of licences.
* The translation service should be loosely coupled with system design so that it can easily be integrated into other platforms.

## 2.6. Assumptions and Dependencies
We assume that the speech that is given to convert to text we assume that the audio is of good enough quality and what is said is of a good enough qaulity that we can use if for functionality like summarising it.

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
5. The test generated should be able to be removed.
6. Users can then share the conversation with each other so that they both have access to it.
7. Some text analysis functions on the conversation would be extremely helpful such as indicating the tone by using sentiment analysis etc.
8. Users should be able to search their whole library for a specific idea, the algorithm should then look for closely related ideas and topics within every recorded conversation and display the results in a way easy to consume.
9. The system should then give a summary of the meeting or conversation and highlight the most important points by making use of natural language processing combined with other technologies or algorithms.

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