In this iteration we will develop the functionality associated to UC6: _Searching near businesses_

# Requirements and Analysis
The application must be able to find those business which are close to the pilgrim. As a consequence, we first have to access their geographical position. If the application is running on a mobile device, we can query the OS for that information since, nowadays, all smartphones and tablets have that functionality embedded. If it were not possible to use that method, we could use the pilgrim's IP address to approximate their location. Nevertheless, in both cases, the pilgrim should have accepted the treatment of their data in the way described here and this confirmation has to be stored in the database.

We also need the geographical position of the business so that we can compare it to the ones provided by the pilgrim's application. This information can be provided by the bussiness owner himself when he registers a business in the system. Since the geographical data may change its format or their units, it is important that every piece of code working with it receives an Abstract Data Type which represent them. In this way, in case geographical data format changed, we would only have to change that part.

All the functionality related to obtaining the geographical position and the calculation between to position should be in a single but this is the programmer's decision.

What has been explained can be summarized with the following diagram: 

# Design

# Implementation

# Testing