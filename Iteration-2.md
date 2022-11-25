In this iteration we will develop the functionality corresponds to UC2: "Communication with pilgrims"

# Requirements and Analysis

The business owners can read and respond to pilgrim's comments. That means that they are able to review if they have new comments and also reply to any comments. The pilgrims can valorate the service offered by the business and give them a score that other users can see.

The way in which they will communicate will be through a forum and to read the messages we will request the data to the database, which will be updated if there is a response or a new comment.


Analysis Diagram:

The entity ReadWriteComments implements the persistence.

![Analysis_UC2](https://user-images.githubusercontent.com/115221547/203869196-8f1b7de2-41e6-4b19-b8c7-0ee99ffd4e88.png)

# Design
All of what has been stated in the previous part can be met following this design.
![designUC2](https://user-images.githubusercontent.com/115180726/204162890-6d3bc00c-9119-44d3-a729-afa08bcc183e.PNG)