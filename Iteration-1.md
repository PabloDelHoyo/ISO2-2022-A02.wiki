In this iteration we will develop the functionality associated to UC1: _Bussiness information management_

# Requirements and Analysis
The application has to be able to add, delete, update and consult every important information of a bussiness. As a consequence, this information has to be stored in a database. Specifically, in one following the relational model because all of us are familiarized with that way of structuring the data. There are several popular relational databases but after considering the pros and cons of each one, we finally opted for PostgreSQL. PostgreSQL is open source and has a permissive software license so the use of it does not affect the license of this program. This database will be the one in charge of storing any persistence piece information that the application may need to retrieve later.

We know there exist abstraction layers between the database and the system called ORM which autmagically map the state stored in a database to a set objects. However, we are not going to include it since we don't have enough experience with them. What we are going to use is a lower level approach provided by Java called JDBC. JDBC is a collection of interfaces to interact with a relational database using SQL. The actual implementation, called driver, is given by the database developer.

Regarding the UI, we all have experience with Java Swing so we decided to use them for the client applications. Moreover, we agreed on using a WYSIWYG plugin for eclipse called WindowBuilder to speed up the development of them.

# Design
In the implementation, special care must be taken when interacting with the database since we are going to directly execute SQL queries which may be constructed using input typed by the user. Therefore, sanitizing it is essential to avoid SQL injections. The mechanism provided by 
JDBC to perform this santizing are very verbose so, for another project, one of our team members developed a friendlier interface using Java 8 new feature lambda functions. His code is under the MIT license so as long as we credit him, we should be complying.

A general overview of the system can be shown in the following diagram. If you need more datails, see the code because we don't use the diagrams for that.
![design](https://user-images.githubusercontent.com/115180726/203639213-46df6c15-ce57-4e4a-a499-fa4e43a5b412.PNG)

# Implementation
Implementation was done by Alberto. He read what Pablo wrote and created a basic Maven project using the most simple
archetype. Then, he copied and pasted Pablo's JDBC wrapper because, at that time, he did not know Maven existed so
he does not have that component as a repository.
# Testing 
The test cases have been implemented using the framework JUnit. 
Surprisingly, the code Alberto wrote passed all them in the first try.