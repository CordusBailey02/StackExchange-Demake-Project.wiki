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

The first window shown to the user is this Login Window. The user has the options to login, create an account, use the forgot password feature, or close the window by clicking cancel.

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

From the create account window, once users receive a code to their email account, they can click the "I have a code" button to submit the code as part of the verification process of an account.

Error popups will appear if the code is: not the correct length [2.13.9], not a number [2.13.10], negative [2.13.11].

If successful, a popup [2.13.12] will appear.

### 2.4 Forgot Password

![04_ForgotPassword](https://github.com/user-attachments/assets/4fa6afe6-ecbb-4a3c-b52d-e3455fc3e98e)

Once an email address is given, users will receive an email to reset their password.

Error popups will appear if the email is: too short [2.13.3], not valid [2.13.4].

If the given email address is valid, a popup [2.13.13] will appear.

### 2.5 Main/Home Window

![05_MainWindow](https://github.com/user-attachments/assets/67dafd10-d1f5-49c1-b334-08879401c629)

This is the main window of the Application, populated with arbitrary, placeholder filler data. From here, users can ask a question, search, access their profile, see 

### 2.6 Ask a Question

### 2.7 Search Results

### 2.8 Communities Tab

### 2.9 Profile

### 2.10 Question Page

### 2.11 Answer Page

### 2.12 Comment Page

### 2.13 Popup Messages

* 2.13.1

* 2.13.2

* 2.13.3

* 2.13.4

* 2.13.5

* 2.13.6

* 2.13.7

* 2.13.8

* 2.13.9

* 2.13.10

* 2.13.11

* 2.13.12

* 2.13.13

* 2.13.14

* 2.13.15
