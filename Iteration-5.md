In this iteration we will develop the functionality associated to UC4: _Login and registration_

# Requirements and Analysis
Nowadays, there exist several options for an application to authenticate their users. Usually, this task is delegated to an authentication server owned by a third party. For example, UCLM does not authenticate the students and staff using their system but they rely on Microsoft.

Since in our budget it is not included the cost associated to third party services, we decided to implement the authentication system from scratch. Every user (Administrator, Pilgrim and Business Owner) will use their email and password to authenticate themselves. If the subsytem in charge of validating of the credentials accepts them, then the server will return a kind of token which will be used by the application in subsequent requests to the server so that they, so this is something which has to be stored.

All of the above can be summarized with the following diagram.

![analysis_uc4](https://user-images.githubusercontent.com/115180726/205175287-d951cdbc-f9e7-4efd-a30d-e7706e88974c.PNG)


# Design
As all users (Administrator, Pilgrim and Business Owner) have the same attributes, we decided to implement one User class which objects can obtain different role. Login and registration are displayed in different windows. The design of the UC4 is shown on below diagram.

![image](https://user-images.githubusercontent.com/115174681/205368408-c60175fa-8e32-46e1-923c-1d14d85ef6e2.png)


# Implementation
The implementation of new classes we add in class diagram, with one difference, the two method of the class User: Login and Registration, are implemented in a control class for authntication because I think is better to put it out of a persistent class in order to reduce the complexity of this class.

# Testing
2 errors found using Black Box test