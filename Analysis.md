## Major Requirements
* The Project must be able to accept a zipped file containing one or more Java program files, evaluate
the correctness of the program code based on an assignment specification.


* The Project must be able to produce a PDF report of the test cases that the program successfully passed and/or failed together with helpful corrective
feedback where relevant, and an overall score for the submission.


## Target Students
Students that are enrolled in Object Oriented Programming 1


## Use Cases 
* _Title:_ **Grading Projects Successful**
<br>_Actor(s):_   OOP1 Student
<br>_Description:_ Student provides the zip file required and the system accepts it and extracts the submissions. The system then processes the java files and based on the assignment's requirements they will receive a pdf which will break down their marks and results. 



* _Title:_ **Test Case Failure**
<br>_Actor(s):_  OOP1 Student
<br>_Description:_ Student will provide the zip files and wait for the system to extract and process the java files. The system will use the test cases to compare what the student did wrong and produce a pdf outlining what was did incorrectly, which test case it failed and why it failed. 

* _Title:_ **Project Does Not Compile**
<br>_Actor(s):_  OOP1 Student
<br>_Description:_  Student will provide the zip files and wait for the system to extract and process the java files. The system will run and return a blank pdf and a notification that the files did not compile


