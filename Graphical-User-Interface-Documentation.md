# Graphical User Interface

## Table of Contents
### 1. Introduction
* 1.1 Reference
### 2. UI Designs

* 2.1. Login

* 2.2 Create Account

* 2.3 Code Window

* 2.4 Forgot Password

* 2.5 Main/Home Window

* 2.6 Ask a Question

* 2.7 Search Results

* 2.8 Communities Tab

* 2.9 Profile

* 2.10 Question Page

* 2.11 Answer Page

* 2.12 Comment Page

* 2.13 Popup Messages

***

## 1. Introduction
The purpose of this document is to provide a complete description of the User Interface that is part of Runtime Terror's Stack Exchange Demake Project.

The main objective is to:

* Understand how the user will transition from one window to another
* Get an overview of each interface design

### 1.1 Reference
The design contained in the document is created using Qt, a cross-platform application development framework for creating graphical user interfaces as well as cross-platform applications that run on various software and hardware platforms such as Windows, Linux, and MacOS.

This specific project makes use of C++ in Qt Creator and XML for the UI and formatting.

URLs: www.qt.io, www.cplusplus.com, www.xml.com

***

## 2. UI Designs

### 2.1 Login

![01_Login](https://github.com/user-attachments/assets/4cca8c96-3136-48f6-84f9-3a30686a272f)

The first window shown to the user is this Login Window. The user has the options to login, create an account [2.2], use the forgot password feature [2.4], or close the window by clicking cancel.

If the user enters wrong or non-existing credentials, a popup [2.13.1] will appear.

Another popup [2.13.2] will appear if the login attempt is successful.

### 2.2 Create Account

![02_CreateAccount](https://github.com/user-attachments/assets/161ad0ba-d546-497b-b4ee-dd77ab8f8280)

This is the create an account form users can fill out the above information to signup. Labels in the window specify specific parameters for some of the inputs. Length limits are set for each input, for example: the interface will not allow the password to be longer than 15 characters.

Error popups will appear if: user's email is too short [2.13.3], user's email is not valid [2.13.4], given username is too short [2.13.5], given password is too short [2.13.6], and passwords do not match [2.13.7].

Another popup [2.13.8] will appear if the create account attempt is successful.

![99_CreateAccountParameters](https://github.com/user-attachments/assets/86c86c4d-7214-4671-b453-f3c686c8c67e)

An example of valid inputs for creating an account. Note that the password field is protected.

### 2.3 Code Window

![03_CodeWindow](https://github.com/user-attachments/assets/35c86474-c65f-4e87-aff4-ef11ab13390a)

From the create account window [2.2], once users receive a code to their email account, they can click the "I have a code" button to submit the code as part of the verification process of an account.

Error popups will appear if the code is: not the correct length [2.13.9], not a number [2.13.10], negative [2.13.11].

If successful, a popup [2.13.12] will appear.

### 2.4 Forgot Password

![04_ForgotPassword](https://github.com/user-attachments/assets/4fa6afe6-ecbb-4a3c-b52d-e3455fc3e98e)

Once an email address is given, users will receive an email to reset their password.

Error popups will appear if the email is: too short [2.13.3], not valid [2.13.4].

If the given email address is valid, a popup [2.13.13] will appear.

### 2.5 Main/Home Window

![05_MainWindow](https://github.com/user-attachments/assets/67dafd10-d1f5-49c1-b334-08879401c629)

This is the main window of the Application, populated with arbitrary, placeholder filler data. From here, users can ask a question [2.6], search [2.7], see communities [2.8], access their profile [2.9], and access questions directly from the feed [2.10].

If the user tries a search but the text box is empty, a popup [2.13.14] will appear.

### 2.6 Ask a Question

![06_AskQuestion](https://github.com/user-attachments/assets/502e14b9-4b15-4492-8341-9f4feb4f3b72)

Here the user can post a question and add an image to go with it.

If the "Upload Image" button is pressed but no file is given, the informational popup [2.13.15] will appear.

### 2.7 Search Results

![07_SearchResults](https://github.com/user-attachments/assets/368f9375-48e5-4c50-8efd-194fc9da497e)

The search results will appear for four categories: Communities, Questions, Answers, and Comments.

### 2.8 Communities Tab

![08_CommunitiesTab](https://github.com/user-attachments/assets/be8a388a-ae4e-4e62-b53f-db5707de8a71)

This shows all the questions for a specific community. The user can follow and unfollow it with the check box.

### 2.9 Profile

![09_Profile](https://github.com/user-attachments/assets/b8df285c-bfcc-4033-b9da-7dc159017ac8)

This is the user's profile, it shows posted questions, answers, comments, and profile picture, which can be changed.

In this window, a user can add: LinkedIn, resume, degree, certificates, and driver's license. And can view the submitted resume, degree, and certificates.

If the user clicks the button to add a file but does not choose any, a popup [2.13.15] will appear.

An error popup will appear if the given LinkedIn: is too short [2.13.16], includes the full URL [2.13.17].

### 2.10 Question Page

![10_QuestionPage](https://github.com/user-attachments/assets/3aae4798-550e-4184-a8c5-7ad676ce21e6)

This is the page where the user can view a question, upvote or downvote, see the uploaded file, and see its answers. The upvote and downvote buttons disappear when the user votes or has already voted.

If no file was submitted by the author, a popup [2.13.18] will appear when the "View File" button is clicked and the button will disappear.

If a user who is not verified for the question's topic tries to answer the question by clicking the "Answer Question" button, an error popup [2.13.19] will appear.

### 2.11 Answer Page

![11_AnswerPage](https://github.com/user-attachments/assets/de3adf6d-4061-4f12-8aa1-7fd7b78d5c78)

Here in the answer window, users can upvote or downvote, and make a comment to the posted answer.

### 2.12 Comment Page

![12_CommentPage](https://github.com/user-attachments/assets/f5ff5b8d-5779-48d2-a4b1-f605e246b173)

In the comment window, users have the choice to upvote or downvote the comment.

### 2.13 Popup Messages

* 2.13.1 Login Failed

* 2.13.2 Login Successful

* 2.13.3 Email Too Short

* 2.13.4 Email Not Valid

* 2.13.5 Username Too Short

* 2.13.6 Password Too Short

* 2.13.7 Passwords Do Not Match

* 2.13.8 Account Created Successfully

* 2.13.9 Code Length is Incorrect

* 2.13.10 Code Not a Number

* 2.13.11 Code is Negative

* 2.13.12 Code Accepted

* 2.13.13 Email Accepted

* 2.13.14 Search Bar is Empty

* 2.13.15 No File Selected

* 2.13.16 LinkedIn Too Short

* 2.13.17 Full URL Not Needed

* 2.13.18 No File Submitted

* 2.13.19 Answer Option Not Available
