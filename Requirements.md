# Software Requirements Specification

## 1. Introduction

### 1.1 Project Overview (TODO: Elaborate this)

The purpose of this document is to describe requirements of the application. More details can be found [here](https://github.com/gokceyucel/SWE573-Spring2017-Bogazici/wiki). 

## 2. System Overview

### 2.1 Twitter Application

#### 2.1.1 Overview
As this software will fetch and aggregate various Twitter data through it's api, an application must be created on Twitter's side. This way, Twitter platform would allow the developer to use it's api using this account. 

#### 2.1.2 Functional Requirements
- An application must be created on Twitter's side. See this [link](https://apps.twitter.com) for more information. Twitter provides a very good and detailed documentation for it's api. See this [link](https://dev.twitter.com/overview/api) for more information.

### 2.2 Twitter Authentication

#### 2.2.1 Overview
Twitter offers applications the ability to issue authenticated requests on behalf of the application itself (as opposed to on behalf of a specific user). Twitter’s implementation is based on the Client Credentials Grant flow of the OAuth 2 specification. 

#### 2.2.2 Functional Requirements
- An access token should be acquired by making a post request to the api with a Base64 encoded api_key and api_secret. These keys should have been obtained in previous step. See this [link](https://dev.twitter.com/oauth/application-only) for more information.
- Obtained access token should be kept in order to make further requests to Twitter Api.

### 2.3 Rest API Requirements

#### 2.3.1 Overview
A rest API should be implemented so that the mobile and/or web clients of the system can use it as a back-end.

### 2.3.2 Functional Requirements
- Express framework will be used for api implementation.
