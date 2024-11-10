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

### 2.3 Code Window

### 2.4 Forgot Password

### 2.5 Main/Home Window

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
