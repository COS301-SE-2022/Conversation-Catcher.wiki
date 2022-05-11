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
 1. The system will be able to receive an audio file as input.<br/>
     1.1. The system will allow users to record an audio file.<br/>
     1.2. The system will allow users to upload an audio file.
 2. The system will allow users to search their library<br/>
     2.1. The system will allow users to search by name of pdf<br/>
     2.2. The system will allow users to search for a specific idea.
 3. The system will return a text summary of a meeting or conversation.<br/>
     3.1. The system will return the summary in a readable format such as a pdf.<br/>
          3.1.1 The system will display the text/pdf in the application for easy access.
     3.2. The system will allow the user to save the text/pdf.<br/>
          3.2.1. The system will allow users to save text/pdf on the cloud.<br/>
          3.2.2. The system will allow users to save text/pdf on the device.<br/>
    3.3. The system will allow users to delete the text/pdf.<br/>
    3.4. The system will allow users to share the pdf with others so that all parties have access to it.<br/>
    3.5. The system will indicate the tone used when converting an audio file to text.<br/>
    3.6. The system will highlight the most important points.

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