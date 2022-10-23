# 1. ORGANIZATION AND ROLES
Our team is comprised of five equally skilled software engineers.

**TODO:** Establish roles

# 2. FUNCTIONAL REQUIREMENTS AND USE CASES
## 2.1 Costumer needs
This is what our costumer wants Pilgrimfy to do

1.*Business owners*
* Add, edit, delete and display business related information
* Read and respond to pilgrim comments
* Make offers to the most active pilgrims on the network

2.*Pilgrims*
* Plan the stages
* Display information on the different paths
* Search for a specific type of resource close to the current position
* Display information about current and future stages
* Create a blog of the route
* Add comments to the businesses

3.*Administrators*
* Number of businesses on Pilgrimfy|
* Number of pilgrims who have used and are using the application
* Number of pilgrims happy with the services (4 / 5 stars)
* Analysis of the most important reviews from pilgrims about businesses

## 2.2 Functional requirements
With the above information, we can obtain the functional requirements

**Business owner**
|FR|Name|
|--|----|
|FR1|Business information management|
|FR2|Communication with pilgrims|
|FR3|Making offers to pilgrims|

**Pilgrims**
|FR|Name|
|--|----|
|FR4|Login and registration|
|FR5|Route management|
|FR6|Searching near businesses|
|FR7|Creating the blog|
|FR8|Rating the businesses|

**Administrators**
|FR|Name|
|--|----|
|FR9| Statistics generation and analysis

## 2.2 Priorities assignment
We created a dependency graph for the requirements to assign the priorities accordingly

![base](https://user-images.githubusercontent.com/115180726/197401243-67e1058c-ee8c-45c7-8cbd-0d4da873bb4b.png)

Using the core idea of [Kahn's algorithm](https://en.wikipedia.org/wiki/Topological_sorting#Kahn's_algorithm), we set the priorities.