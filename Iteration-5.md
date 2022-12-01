In this iteration we will develop the functionality associated to UC4: _Login and registration_

# Requirements and Analysis
Nowadays, there exist several options for an application to authenticate their users. Usually, this task is delegated to an authentication server owned by a third party. For example, UCLM does not authenticate the students and staff using their system but they rely on Microsoft.

Since in our budget it is not included the cost associated to third party services, we decided to implement the authentication system from scratch. Every user (Administrator, Pilgrim and Bussiness Owner) will use their email and password to authenticate themselves. If the subsytem in charge of validating of the credentials accepts them, then the server will return a kind of token which will be used by the application in subsequent requests to the server so that they, so this is something which has to be stored.

All of the above can be summarized with the following diagram.

![analysis_uc4](https://user-images.githubusercontent.com/115180726/205175287-d951cdbc-f9e7-4efd-a30d-e7706e88974c.PNG)


# Design

# Implementation

# Testing