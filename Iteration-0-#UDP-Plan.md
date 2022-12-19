# 1. ORGANIZATION AND ROLES
Our team is comprised of five equally skilled software engineers. It was decided on the second meeting that Pablo del Hoyo Abad was going to be the secretary and Alberto Díaz Núñez the project leader. Moreover, in that meeting, we decided to work in groups in such a way that it is intended that each one works on parts which do not depend on each other. However, flexibility is not an issue for none of us so depending on the deadlines and the specific knowlege one person can have when implementing a concrete part, the groups may change their members. These are the teams.

* Team 1 (Requirements & Analysis): Pablo del Hoyo Abad and Raúl Moya Campillos
* Team 2 (Design): Maja Swierk and David Carrobles Illán
* Team 3 (Implementation & Testing): Alberto Díaz Núñez and Fernando Potenciano Santiago

# 2. FUNCTIONAL REQUIREMENTS AND USE CASES
## 2.1 Customer needs
This is what our customer wants Pilgrimfy to do

1. *Business owners (BO)*
* FR.BO.01. Add, edit, delete and display business related information
* FR.BO.02. Read and respond to pilgrim comments
* FR.BO.03.  Make offers to the most active pilgrims on the network

2. *Pilgrims*
* FR.P.01. Plan the stages
* FR.P.02. Display information on the different paths
* FR.P.03. Search for a specific type of resource close to the current position
* FR.P.04. Display information about current and future stages
* FR.P.05. Create a blog of the route
* FR.P.06. Add comments to the businesses

3. *Administrators*
* FR.A.01. Number of businesses on Pilgrimfy|
* FR.A.02. Number of pilgrims who have used and are using the application
* FR.A.03. Number of pilgrims happy with the services (4 / 5 stars)
* FR.A.04. Analysis of the most important reviews from pilgrims about businesses

## 2.2 Functional requirements
With the above information, we can obtain the functional requirements

**Business owner**
|FR|Name|
|--|----|
|FR.BO.01|Business information management|
|FR.BO.02|Communication with pilgrims|
|FR.BO.03|Making offers to pilgrims|

**Pilgrims**
|FR|Name|
|--|----|
|FR.P.01|Login and registration|
|FR.P.02|Route management|
|FR.P.03|Searching near businesses|
|FR.P.04|Creating the blog|
|FR.P.05|Rating the businesses|

**Administrators**
|FR|Name|
|--|----|
|FR.A.01| Statistics generation and analysis

## 2.2 Assumptions
We have decided that there is going to be one functional requirement for each use case. Moreover, our intention is that every iteration is used to develop one use case.

## 2.3 Priorities assignment
We created a dependency graph for the requirements to assign the priorities accordingly

![base](https://user-images.githubusercontent.com/115180726/197401243-67e1058c-ee8c-45c7-8cbd-0d4da873bb4b.png)

Using the core idea of [Kahn's algorithm](https://en.wikipedia.org/wiki/Topological_sorting#Kahn's_algorithm), we set the priorities.

# 3. Application architecture
The application will have a frontend and a backend. The frontend is the part of the system which all users face. This corresponds mainly to the User Interface (UI). On the other hand, all the bussiness logic is found on the backend. Everytime a user does one action in the frontend, 
it is sent to the backend where specific business rules decide how to update the system state. Once it processed, the frontend is updated according to the result obtained from the backend.

# 4. Use Case Diagrams

![Pilgrimfy_admin](https://user-images.githubusercontent.com/115221495/202408140-d38273d5-5ec3-4ce8-bec5-d335727f6d8c.jpg)
![Pilgrimfy_user](https://user-images.githubusercontent.com/115221495/202408152-141baed9-f24a-47ad-a8c9-0102f9ae5606.jpg)
![Pilgrimfy_buss](https://user-images.githubusercontent.com/115221495/202424878-5ad6ca3d-f0ac-49e1-91c4-e2135979d865.jpg)
![Pilgrimfy_prim](https://user-images.githubusercontent.com/115221495/202424885-a783c379-fc5b-44eb-8d63-999dc2be8cfb.jpg)


# 5. Time Estimation
To estimate the time needed for developing our software, we will create 4 tables: one for server-side application, one for pilgrims, the other one for business owners and last but not least: for application owner. Then we will sum all values in another table.

## 5.1 Server estimation
|FR|UC|Name|Priority|Reqs|Analysis|Design|Implementation|Testing|
|--|--|----|:--------:|:----:|:--------:|:------:|:--------------:|:-------:|
|FR.1|UC1|Business information management|1|0.5|2|2|5|4|
|FR.2|UC2|Communication with pilgrims|2|1|2|5|5|3|
|FR.3|UC3|Making offers to pilgrims|4|0.5|1|6|6|4|
|FR.4|UC4|Login and registration|2|0.5|0.5|2|3|2|
|FR.5|UC5|Route management|1|1|2|7|3|3|
|FR.6|UC6|Searching near businesses|2|0.5|1|7|6|4|
|FR.7|UC7|Creating the blog|2|0.5|0.5|6|5|4|
|FR.8|UC8|Rating the businesses|2|1|1|3|3|3|
|FR.9|UC9|Statistics generation and analysis|3|0.5|1|9|5|2|

## 5.2 Pilgrims estimation (client)
|FR|UC|Name|Priority|Reqs|Analysis|Design|Implementation|Testing|
|--|--|----|:--------:|:----:|:--------:|:------:|:--------------:|:-------:|
|FR.4|UC4|Login and registration|2|0.5|0.5|3|1|1|
|FR.5|UC5|Route management|1|1|1|5|2|2|
|FR.6|UC6|Searching near businesses|2|0.5|1|6|5|3|
|FR.7|UC7|Creating the blog|2|0.5|0.5|4|4|2|
|FR.8|UC8|Rating the businesses|2|1|1|3|3|3|

## 5.3 Business owners estimation (client)
|FR|UC|Name|Priority|Reqs|Analysis|Design|Implementation|Testing|
|--|--|----|:--------:|:----:|:--------:|:------:|:--------------:|:-------:|
|FR.1|UC1|Business information management|1|0.5|1|1|4|3|
|FR.2|UC2|Communication with pilgrims|2|1|1|4|3|2|
|FR.3|UC3|Making offers to pilgrims|4|0.5|1|5|5|3|
|FR.4|UC4|Login and registration|2|0.5|0.5|3|1|1|

## 5.4 Application owner estimation (client)
|FR|UC|Name|Priority|Reqs|Analysis|Design|Implementation|Testing|
|--|--|----|:--------:|:----:|:--------:|:------:|:--------------:|:-------:|
|FR.4|UC4|Login and registration|2|0.5|0.5|3|1|1|
|FR.9|UC9|Statistics generation and analysis|3|0.5|1|7|4|2|

## 5.5 Overall estimation
|FR|UC|Name|Priority|Reqs|Analysis|Design|Implementation|Testing|
|--|--|----|:--------:|:----:|:--------:|:------:|:--------------:|:-------:|
|FR.1|UC1|Business information management|1|1|3|3|9|7|
|FR.2|UC2|Communication with pilgrims|2|2|3|9|8|5|
|FR.3|UC3|Making offers to pilgrims|4|1|2|11|11|7|
|FR.4|UC4|Login and registration|2|2|2|11|6|5|
|FR.5|UC5|Route management|1|2|3|12|5|5|
|FR.6|UC6|Searching near businesses|2|1|2|13|11|7|
|FR.7|UC7|Creating the blog|2|1|1|10|9|6|
|FR.8|UC8|Rating the businesses|2|2|2|6|6|6|
|FR.9|UC9|Statistics generation and analysis|3|1|2|16|9|4|

The total number of hours needed for developing and testing our application amounts to 250. We are supposed to finish iterations on the 20th of December.

We will create three groups - one for the Requirements and Analysis, one for Design and one group for Implementation and Testing. Since the people in charge of the requirements and the analysis are also good at designing, sometimes they might help if the have nothing to do on that day. The calendar shown here is the one that results after some corrections have been made.

![November calendar](https://github.com/PabloDelHoyo/ISO2-2022-A02/blob/documentation/it0/cal1.png?raw=true)
![December calendar p.1](https://github.com/PabloDelHoyo/ISO2-2022-A02/blob/documentation/it0/cal2.png?raw=true)
![December calendar p.2](https://github.com/PabloDelHoyo/ISO2-2022-A02/blob/documentation/it0/cal3.png?raw=true)
![Groups info](https://github.com/PabloDelHoyo/ISO2-2022-A02/blob/documentation/it0/cal4.jpg?raw=true)

## 5.6 Calendar corrections
* Implementation could not be finished on time on 24/11/2022 mainly because the research about Maven took longer than expected. To compensate it, we have taken away two hours from testing to give them to implementation but we have increase it one with respect to the previous planification. Therefore, the day ends up with the planification done.
* Some of us mistunderstood the calendar and started developing UC2 for the second iteration instead of UC5, which is the one that corresponded. After a deep analysis, we realized that, in fact, we can develop first UC2 and then UC5 because it can be seen that order is a valid topological order. Moreover, we think that the time estimations can be left untouched, so this change won't affect the cost nor the time this project is meant to finished.

# 6. Budget estimation
Each member of our team has the same cost of working hour, which amounts to 25€. Each team consists of two members, so working hour for a team costs 50€. Iteration 0 costs 1000€, and the last iteration in which will be executed the transition phase - 2000€. Assuming that our project does not require any additional expenses, the total cost of finishing our project will be 15500€ (50€ * 250h + 1000€ + 2000€).

# 7. Notes
* For iteration 3, my teammates forgot to set the base branch in the Pull Request opened to merge the changes in `it3/testing` to `it3/route-management` so it was set to `main`, the default one. The problem is that, because of that, now `it3/testing` and `it3/route-management` contained the same commits to be merged to `main` except for the ones containing the testing in `it3/testing`. So when they merged `it3/testing` into `main`, the commits in `it3/route-management`
were also merged. Github detected this and automatically closed `it3/route-management`. Since some tests failed, we decided to create a new branch from `main` called `it3/solve-bugs`, where the source code was modified so that it passed the test cases. Then a Pull Request was opened in that branch and then merged into `main`. This is done in this way because changes to `main` can only be done via Pull Request.
* For iteration 4, Alberto couldn't review the code produced in that iteration before merging into main because his computer broke so his functions were delegated to Pablo.
* Iteration 7 was merged by Pablo because Github did not allow to automatically merge the iteration branch into main because of merge conflicts. Since Pablo was the only one who knew how to solve that issue, Alberto told him and, when Pablo had an empty time slot, he solved it and merge the branch
* On 09/12/2022, `main` should have been merged into `realease`. However, when testing it we realize that the application was not reliable enough so we decided to wait one week.
* On 16/12/2022, design for it9 was not merged when it was planned because Alberto and Pablo had several doubts about it. As a consequence, they took some time last weekend to think about it carefully. On Monday, they finally understood we you did and, therefore, it was merged on that day.