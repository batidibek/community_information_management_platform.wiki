# 1. Description

Community information management platform is a website which will basically allow users to search, join, read and contribute to a **community**, any community they want to find out or interested in. In this platform users also may create their own communities and define community specific data types. 

Some of the main features of the platform are; new user registration, login, logout, create and join a community, post, define community specific data type, etc.

# 2. Functional Requirements

## 2.1 User Types

There are two types of users: _Visitor and System User_. Each user type has different access level on the website.

### 2.1.1 Visitor
**2.1.1.1** A visitor can only see the content of the website.   
**2.1.1.2** A visitor search and read all communities.  
**2.1.1.3** A visitor can see the usernames.  
**2.1.1.4** A visitor cannot see system users' profiles.  
**2.1.1.5** A visitor cannot post on communities.  
**2.1.1.6** A visitor cannot create, join, edit, delete communities.   
**2.1.1.7** A visitor must sign up to become a system user.  

### 2.1.2 System User
**2.1.2.1** A system user can do anything which a visitor can do on the website.    
**2.1.2.2** A system user can login, logout and delete his/her account anytime.  
**2.1.2.3** A system user can create as many as communities he/she wants.  
**2.1.2.4** A system user can delete his/her own communities.  
**2.1.2.5** A system user can join and post to any community.   
**2.1.2.6** A system user can define community specific data types to any community.  
**2.1.2.7** A system user can see other system users' profiles.  
**2.1.2.8** A system user can edit any field on his/her own profile.     

## 2.2 Sign Up & Login / Logout

### 2.2.1 Sign Up (Registration)
**2.2.1.1** It is a mandatory procedure to become a system user in the platform.  
**2.2.1.2** _Name, surname, username, e-mail and password_ are required and only fields to sign up.  
**2.2.1.3** A username is unique and every user must have different usernames. If there is a username conflict, system should warn the user and ask for another username.  
**2.2.1.4** An email address cannot be used for registration, if there is an active user account registered via same email address.  
**2.2.1.5** A confirmation mail should be sent to user for account verification.   

### 2.2.2 Login / Logout
**2.2.2.1** A user can login with her/his username or email adress, and password.  
**2.2.2.2** System should warn user when username, email adress or password is incorrect.  
**2.2.2.3** "Forgot Password" function helps users to reset their passwords via email.  
**2.2.2.4** A user can logout anytime; he/she must login to platform when logged out.

### 2.2.3 Delete Account
**2.2.3.1** A user can delete his/her own account anytime.  
**2.2.3.2** Deleted accounts' mail addresses can be used for a new user registration.

## 2.3 Community

### 2.3.1 Creating New Community

**_Community Fields_**   

Name: _text_  
Description: _text_  
Community Specific Data Types: _see 2.4_   

**2.3.1.1** A community must have _a name, description, semantic tags and community specific data types_.  
**2.3.1.2** Community names should be unique for each community.  
**2.3.1.3** Every community has a primitive community specific data type(a post) which has _a title, body(description), and semantic tag_ fields; so that users can post on a community even if nobody defined a community specific data type.
  

### 2.3.2 Editing a Community
**2.3.2.1** Community names cannot be edited.  
**2.3.2.2** Community description can be edited by community builder.  
**2.3.2.3** Community semantic tags can be added/edited by community builder.  

### 2.3.3 Deleting a Community  
**2.3.3.1** A community can be deleted by its builder.  

### 2.3.4 Joining / Leaving a Community
**2.3.4.1** A user can join any community.  
**2.3.4.2** A user can post on a community after joining it.  
**2.3.4.3** A user can leave a community anytime.  
**2.3.4.4** A community can have unlimited number of joined users.  

### 2.3.5 Searching for / Viewing a Community
**2.3.5.1** Visitors and users can search for communities and read the content of them.  
**2.3.5.2** In community search results, _search phrase_ should match with the _community name_ or _semantic tags_.

### 2.3.6 Posting on a Community
**2.3.6.1** Only users can post on a community.  
**2.3.6.2** A user must select one of the community specific data types or build a new one to post.  
**2.3.6.3** A user can edit/delete his/her own posts.  
**2.3.6.4** A community builder can delete any post under his/her own community.  
**2.3.6.5** A user must fill required fields of the community specific data while posting. _Semantic Tag_ is an optional field.  
**2.3.6.6** A user can save an incomplete post to submit it later.  

## 2.4 Community Specific Data Types (CSDT)

**_CSDT Fields_**

Title: _text_   

Custom fields:    
- Name: _text_  
- Data Type: _text, date, number, geolocation, image, video, audio, URI, email, color, country, city, countdown, temperature, precipitation, year, hyperlink_   
- Necessity: _Required_ or _Optional_   

Semantic tags:


**_Primitive CSDT (Post)_**

Title: _text_  
Body (Description): _text_   
Semantic tags:

### 2.4.1 Creating a CSDT
**2.4.1.1** Every user can create a CSDT in any community.  
**2.4.1.2** Community specific data types are consist of _a title, custom fields, and semantic tags_.   
**2.4.1.3** CSDT names should be unique in a community.  
**2.4.1.4** CSDT builder should specify the name of the CSDT and custom fields with their _name, data type and necessity_.  


### 2.4.2 Editing a CSDT
**2.4.2.1** Every CSDT can be edited except primitive CSDT by its owner and the community builder.  
**2.4.2.2** All fields are editable in a CSDT.  

### 2.4.3 Deleting a CSDT
**2.4.3.1** Every CSDT can be deleted except primitive CSDT by its owner and the community builder.  