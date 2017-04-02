# Software Requirements Specification

## 1. Introduction
>### 1.1 Project Overview (TODO: Elaborate this)

The purpose of this document is to describe requirements of the application. More details can be found [here](https://github.com/gokceyucel/SWE573-Spring2017-Bogazici/wiki). 

## 2. System Overview

### 2.1 Twitter Application

#### 2.1.1 Description
As this software will fetch and aggregate various Twitter data through it's api, an application must be created on Twitter's side. This way, Twitter platform would allow the developer to use it's api using this account. 
#### 2.1.2 Functional Requirements
- An application must be created on Twitter's side. See this [link](https://apps.twitter.com) for more information. Twitter provides a very good and detailed documentation for it's api. See this [link](https://dev.twitter.com/overview/api) for more information.

### 2.2 Membership System

#### 2.2.1 Description
Each user must create an account in order to use this application. This membership feature requires  user's twitter account information as well. A twitter login feature should be implemented.
#### 2.2.2 Functional Requirements
- A Twitter account is required in order to create a user account.
- System should provide Twitter Login feature for easy account creation.
- Basic user information must be obtained from the person's Twitter account (like name, surname and email) and stored in database.

