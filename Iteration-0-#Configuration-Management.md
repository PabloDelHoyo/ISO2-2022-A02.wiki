# 1. Branches
In each iteration we will develop one functional requirement. Because we identified 9 functional requirements, we decided to create following branches:
* 9 branches in total, 1 for **implementation** of each iteration (e.g. it1)
* Testing will be done in the same branch as the iteration because we would like to have all the context associated with an iteration in a single place. This is a matter of preference and we agree that all of us like that.
* 1 **documentation** branch for files needed for wiki
* 1 **main** development branch - it's where the iterations get merged
* 1 **realease** where stable code will live. For this project, we decided that every Friday all the contents in **main** branch will be merged into that branch.

# 2. Versioning
The format of versioning is M.m.p (Major.Minor.Patch). We are starting with the version number 0.0.0. For each iteration we will be increasing the number of ‘Minor’, e.g.:
* iteration 1 - v.0.0.0
* iteration 3 - v.0.2.0
* and so on...

If the minor error occurs, it will be solved on corresponding testing branch and the ‘Patch’ number will be increased, e.g.:
* 1 bug fix in iteration 3: v.0.2.1
* 4 bug fixes in iteration v.6: 0.6.4
* and so on...

Once testing has been done for one iteration, the next commits will be annotated using a lightweight tag specifying the version of the code which will depend on the number of bug fixes after the test cases have been written.

1. Iteration 1: v.0.0.0 -> v.0.1.0
In this iteration we add the functionality of _business information management_. If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.1.N.

2. Iteration 2: v.0.1.0 -> v.0.2.0
In this iteration we add the functionality of _route management._ If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.2.N.

3. Iteration 3: v.0.2.0 -> v.0.3.0
In this iteration we add the functionality of _communication with pilgrims_. If there are N errors in the implementation, they will be fixed on the the same branch and the number of the software version will change to 0.3.N.

4. Iteration 4: v.0.3.0 -> v.0.4.0
In this iteration we add the functionality of _login and registration._ If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.4.N.

5. Iteration 5: v.0.4.0 -> v.0.5.0
In this iteration we add the functionality of _searching near businesses_. If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.5.N.

6. Iteration 6: v.0.5.0 -> v.0.6.0
In this iteration we add the functionality of _creating the blog_. If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.6.N.

7. Iteration 7: v.0.6.0 -> v.0.7.0
In this iteration we add the functionality of _rating the businesses_. If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.7.N.

8. Iteration 8: v.0.7.0 -> v.0.8.0
In this iteration we add the functionality of _statistics generation and analysis_. If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.8.N.

9. Iteration 9: v.0.8.0 -> v.0.9.0
In this iteration we add the functionality of _making offers to pilgrims_. If there are N errors in the implementation, they will be fixed on the same branch and the number of the software version will change to 0.9.N.

After researching about Maven, we realized that there exist a conventions for projects using that tool to indicate that the code changes rapidly because it is under heavy development. The conventions is to label those version with SNAPSHOT. So, for example, a valid version tag would be 0.7.0-SNAPSHOT.
