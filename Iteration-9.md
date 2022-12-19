In this iteration we will develop the functionality associated to UC3: _Making offers to pilgrims_

# Requirements and Analysis
The offers have to be made to those users who have agreed on receiving them. As a consequence, this confirmation must be stored in the database as well. An offer has an issuer which, for this application, is a business and a receiver, which is a pilgrim. The offers should be send to the most active pilgrims, so the information gathered with `Statistic` should be used. The logic which controls which pilgrim receives which offer from different business owner should be stored in a separate class.

What has been said can be summarized with the following diagram.

![analysis_uc3](https://user-images.githubusercontent.com/115180726/207934642-c91e7893-34fc-44ba-83e3-db71c6a238b5.PNG)

# Design
Below there is a diagram representing the overall design for the UC3. Class _Offers_ stores the list of users, who have agreed to receiving offers. It is possible to add or remove a user from the list. Each offer has an issuer (business owner) and a receiver (user).

![image](https://user-images.githubusercontent.com/115174681/208152922-19048536-8d4d-4a2c-b899-2f106d603ac0.png)

# Implementation
Here we implemplent the classes with their corresponding attributes and methods for the part of the offers.

# Testing