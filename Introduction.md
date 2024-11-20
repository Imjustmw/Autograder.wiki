Welcome to the Autograder wiki!
# Autograder Project
# COMP 3607 - OBJECT ORIENTED PROGRAMMING 2

Team Members:

 
- Jonathan Joseph - 816032311
- Matthew Roodal - 816024135
- Joshua Weekes - 816032626 
- Naomi Dookeran - 816026826
- Aarti Jessica Sirju - 816035928 

## Project Scope

Autograder for Object-Oriented Programming Assignments (JAVA only).
The project focuses on designing, developing an automated judging/grading system that can be utilized to grade and mark assignments
from Object Oriented Programming. \
The system must: \
    - Accept a ZIP file containing one or more .java files.\
    - Evaluate the correctness of the code based on predefined test cases from the assignment specification.\
    - Produce a PDF report with the results of test cases (pass/fail) and provide feedback where necessary.\
    - Calculate and present an overall score for the submission based on the test results.
    
The solution must:\
    - Be implemented in Java.\
    - Include at least three design patterns (excluding Singleton).\
    - Conform to SOLID design principles.\
    - Be evaluated using a test suite.\
    - Be packaged as a Maven project.


## Conformance to SOLID Design Principles
_**Single Responsibility Principle:**_
A class should have only one reason to change, meaning it should focus on one responsibility or functionality.
Break down the system into small, cohesive classes, each handling a specific responsibility.
Avoid mixing concerns like data handling, business logic, and presentation in a single class.

_**Open/ Closed Principle:**_
Classes should be open for extension but closed for modification.
Design using interfaces and abstract classes so functionality can be extended without altering existing code.
Use polymorphism to allow different behaviors to be plugged in dynamically, adhering to existing contracts.

_**Liskov Substitution Principle:**_
Subtypes must be substitutable for their base types without altering the correctness of the program.
Ensure derived classes honor the behavior and constraints of their base class.
Avoid overriding base class methods in a way that changes expected behavior.

_**Interface Segregation Principle:**_
A class should not be forced to implement interfaces it does not use.
Break large interfaces into smaller, more focused ones.
Ensure each interface represents a single functionality, allowing classes to implement only what they need.

_**Dependency Inversion Principle:**_
High-level modules should not depend on low-level modules; both should depend on abstractions.
Use dependency injection to pass dependencies via constructors or setters.
Depend on interfaces or abstract classes rather than concrete implementations to promote flexibility.



