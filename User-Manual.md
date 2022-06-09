The user manual should start by briefly describing the project in lay-mans terms (avoid technical terms). Include screenshots of the UI (Web, Mobile, etc.) and nicely label each graphic. It is essential to have a logical flow to the document that makes sense. An example user manual will be uploaded to ClickUp for reference purposes. The detailed description of use cases should be only for the use cases that are already implemented (no imaginary or `we may have use cases).

# Project Description
The conversation catcher is a mobile app that is used to record a conversation and convert it into structured text that can be analysed to extract the main and important ideas of the conversation. Conversation catcher can be used in corporate environments to automatically create minutes for any meeting. This app can also be used as a personal tool to record and summarise any conversation in a structured manner which allows a user to store the key ideas of important conversations. <br>
The app allows users to record a conversation/meeting or upload a recording to the app. This recording will be translated and summarised in the app to produce a pdf that the user can view. This pdf can be downloaded and shared with other users. Additionally, an idea can be searched and all conversations where that idea was discussed will be included.

# Flow of usage
## Registration
![Register](https://user-images.githubusercontent.com/93339899/167809881-5d3e3b26-69a1-4a34-8a61-b3e5cd68d8e9.png)
* If the user is already registered then they click on the link under the register button that will then take you to the login.
* If the user is not already registered then they need to follow the following steps in order to register:
  * The user enters their email address in the email field.
  * The user enters their password for the app in the password field.
  * Once the previous two steps are filled in click the register button to register for the app this will then take them to the app's home page.
    * If the user didn't fill in the two fields correctly or at all an error message is displayed.

## Login
![Log in](https://user-images.githubusercontent.com/93339899/167809904-45b1f618-24cb-4e10-b609-8a662cef6dca.png)
* To log in to the app the following steps are followed:
  * The user enters their email address in the email field.
  * The user enters their password for the app in the password field.
  * Once the previous two steps are filled in click the login button to log in to the app this will then take them to the app's home page.
    * If the user didn't fill in the two fields correctly or at all an error message is displayed.
    * If the login fails because they are not registered an appropriate message is displayed.

## Home
![Home](https://user-images.githubusercontent.com/93339899/167809935-a2a85c4e-c364-43a0-8f6e-ff6fdcc3e70c.png)
* This is the landing page that logged in users start at.
* The top of the page has the most recently created pdf for easy access for the user and the user can interact with them in a similar way as to when they interact with pdfs on the view all page.
* Under the recent pdfs there are two buttons:
  * The top button that takes the user to the view all page where they have they can view the rest of their pdfs.
  * The bottom button takes the user to the app's settings.
* At the bottom of the page is the interface for making and uploading a recording that will be explained under the headings that follow.
  * The left button is for making a recording in-app to upload and the right one is for uploading a recording from the device.

## Recording
![Recording](https://user-images.githubusercontent.com/93339899/167810011-262d249b-03db-493a-8b1a-2ade93ddaec0.png)
* This shows what it looks like when a recording is being made in-app.
  * The icon becomes blue and a triangle from a grey microphone, this is how you know that it is recording.

## Stop Recording
![Stop Recording](https://user-images.githubusercontent.com/93339899/167810041-9006b903-64aa-4448-b400-61df729d7c6e.png)
* When the blue triangle for recording is pressed the recording is stopped/paused.
  * A popup comes up to choose the next action which when selected does the following:
    * Convert audio: uploads the recording to be converted.
    * Resume recording: which resumes the recording that is being made in-app
    * Discard recording: This discards the recording being made and returns to the normal home screen.

## Upload Recording
![Upload recording](https://user-images.githubusercontent.com/93339899/167810069-0dbc0d48-3902-4927-a36e-472a5b483795.png)
* This is the right button of the recording buttons. This allows you to upload an existing recording from your phone.
  * The user clicks on the file icon which will allow them to choose the file to upload from their device.

## Recording selected
![Upload recording file](https://user-images.githubusercontent.com/93339899/167810084-495fa915-f1e6-480c-b225-501b31cfd9b8.png)
* When a recording has been selected from the device, the recording's name of it is displayed and the user can now press the upload button to start the conversion.

## View All
![View All](https://user-images.githubusercontent.com/93339899/167810161-bbe5b992-9a19-4b6a-9b45-982584d2c3b8.png)
* This page allows the user to view all their pdfs and interact with them. They can do all the following with them:
  * Order the pdfs by date or name.
    * In the bottom right corner.
  * Search for an idea in the pdfs.
    * Search bar on top of the page.
  * View the pdf
    * By clicking on the pdf
  * Download - By pressing the cloud icon on the pdf they can download the pdf to their device.
  * Move to only cloud - By pressing the file icon on the pdf they can remove the pdf from local storage so that it is only available online.
  * When the three-circle button is in the middle of the bottom of the page (seen in more options image) is pressed the following options come up that allows you to select multiple pdfs 
    * Rename - The user can select the pdf (edit name image and edit name popup image)
    * Delete - They can select multiple pdfs to delete (delete image and delete prompt image)
    * Share - They can select multiple pdfs to share (similar to delete)

## More options
![More options](https://user-images.githubusercontent.com/93339899/167810172-334204e5-9fb2-44e6-a91c-1ce0f1b31eb5.png)


## Edit Name
![Edit name](https://user-images.githubusercontent.com/93339899/167810311-a4399d92-9c1f-40e4-8167-84c447a25c5f.png)


## Edit Name Popup
![Edit name popup](https://user-images.githubusercontent.com/93339899/167810321-c0b4c065-99ef-42f7-bfec-bd702297b97c.png)


## Delete
![Delete](https://user-images.githubusercontent.com/93339899/167810349-87104116-ead7-4c47-8652-24f6e09032bd.png)


## Delete Prompt
![Delete prompt](https://user-images.githubusercontent.com/93339899/167810361-37a3def4-3fe6-43ca-b514-ff223a0615e3.png)


## Settings
![Settings](https://user-images.githubusercontent.com/93339899/167810500-04a3e3e8-8b4a-4b93-b709-cedfa65cc533.png)
* This is the settings page for the app which has the following options:
  * Change email
  * Change password
  * Change colour
  * Log out

## Change email
![Change Email](https://user-images.githubusercontent.com/93339899/167813877-9d9006e8-bb0a-4f0a-88c0-b93ca5b93bcd.png)
* The first field is the new email to change your account's email to.
* The second field is for verifying the email where the new email is repeated.
* Once the two fields are filled in click the change email button to change the email this will then take the user to the settings page.

## Change password
![Change password](https://user-images.githubusercontent.com/93339899/167813891-218abdf0-e55b-4448-b502-fd3a49988388.png)
* The first field is the new password to change your account's password to.
* The second field is for verifying the password where the new password is repeated.
* Once the two fields are filled in click the change password button to change the password this will then take the user to the settings page.

## Reset password
![Reset password](https://user-images.githubusercontent.com/93339899/167813909-a4b3f844-4ff6-41ba-8b09-56d8e16ec08a.png)
* The page has a reset password button which sends an email to the user's email to reset the password.

## Change colour
![Change colour](https://user-images.githubusercontent.com/93339899/167813948-bd135039-cc33-4561-9650-d3d6dcf08d18.png)
* This page allows users to choose the colour to change to the colour of the app.
