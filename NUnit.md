## Writing test with NUnit Frameworks

In the project, there were some basic tests for the applications with **NUnit**, so we choose to work with it too. All of the tests are written in UnitTests/Test.cs.  
We wrote tests based on the result of the measuring of OpenCover and created an issue, so we could see the movement of the coding.  
With every commit, we've got closer and closer to make the coverage almost 100%.  

First, we created tests associated with the no argument constructor in EmailAttribute.cs  
Then we decided to write tests about the overriden method, IsValid, which had some parts, which never had to run because of the values of the inputs.  

After we added a few more tests, we got this result from OpenCover:
![](http://i68.tinypic.com/16m5bwm.png)