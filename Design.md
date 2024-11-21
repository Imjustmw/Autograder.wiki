## Design Patterns Used
**Factory Method:**
Creational Design Pattern:
Provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.
Used when the exact types and dependencies of the objects your code should work with is unknown.
Used to provide a library or framework with a way to extend its internal components.
Example From Code: ClassTest, implemented by ChatBotGeneratorTest, ChatBotTest, ChatBotPlatformTest and ChatBotSimulationTest.

**Template Method:**
Behavioural Design Pattern
Defines the skeleton of an algorithm in the superclass but lets subclasses override specific steps of the algorithm without changing its structure.
Used to let clients extend only particular steps of an algorithm, but not the whole algorithm or its structure.
Used when there are classes that contain almost identical algorithms with some minor differences.
Example from code: AssignmentTest, App, GradingStrategy and AssignmentTestFactory.

**Strategy Method:**
Behavioral Design Pattern
Defines a family of algorithms, putting each of them into a separate class to make their objects interchangeable.
Differentiates variants of an algorithm within an object and is able to switch from one algorithm to another during runtime.
Distinguishes similar classes that only differ in the way they execute some behavior. 
Isolates the business logic of a class from its implementation details.
Example from code: GradingStrategy interface, implemented by the concrete classes: FileExtractionStrategy, TestExecutionStrategy and FileCompilationStrategy. 

**Benefits of Design Patterns Chosen:**
- Creational Pattern - Factory Method 
1. Adheres to Open Closed Principle
2. Provides a easy to maintain code infrastructure and provides flexibility


- Template Method
1. Code Reuse 
2. Consistency
3. Easy to extend and add new behaviours 
4. Easy to maintain and debug since all the logic is in one place

- Strategy Method 
1. Provides Flexibility
2. Adheres and promotes the Open Closed Principle
3. Each algorithm is self contained
4. Reduces Complexity 




## Solid Principles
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

When considering all SOLID principles, the code written for our assessment was designed to not violate any of the principles. 
To ensure Single Responsibility Principle, in our soltuion, each class was designed for one specific purpose and was not overloaded
with multiple responsibilites. For Open-Closed principle, this was achieved by utilizing abstractions with interfaces, like the Strategy Interface
which was implemented in the code solution. 
To obey Liskov's Substitution Principle, abstractions were also used to ensure subclasses could be used interchangeably 
alongside their parent classes. It was ensured that subclasses were not designed to override methods that could potentially cause the parent's 
expected behaviour to change. 
Interface Segregation Principle was adhered to by the solution by ensuring that no classes were forced to use interfaces it did not need 
or use. The Strategy interface was used as it encompasses specific behaviours that are all independent of each other as well. 
The Dependency Inversion principle was also followed with the use and implementation of abstractions throughout the code solution as well. 




## Class Diagram


![UML class (7)](https://github.com/user-attachments/assets/c6092436-f9c1-42c1-8be6-9672d54bbd50)

