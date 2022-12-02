In this iteration we will develop the functionality associated to UC8: _Rating the businesses_

# Requirements and Analysis

The pilgrims that have used the service of a business must be able to give a score to the business from 0 to 10.

The ratings will be store and other users can see the average score of the business.

![UC8-Analysis](https://user-images.githubusercontent.com/115221547/204576991-b10ee287-782b-485b-bccc-cfe1fa4cb231.png)

The entity Ratings involves persistence.

# Design
Below class diagram shows the overall design of the UC8. Functionalities include rating the businesses by users (only if they have used its services) and showing the average rating scored by a given business.
![image](https://user-images.githubusercontent.com/115174681/204868914-07121e83-fcb4-4256-85cc-b2f5cf1d07b5.png)

# Implementation
Implementation done following the design. No important decision had to be made when implementing it. I just modified the Bussiness class and add the rating panel.

# Testing
One exception was uncatch while testing.