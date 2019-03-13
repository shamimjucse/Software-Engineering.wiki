****
****

# Unit Testing Tools
UNIT TESTING is a level of software testing where individual units/ components of a software are tested.Unit Testing Tools are used to advance the Unit Testing process.

There are different types of Unit Testing tools.Some are noted here along with their advantages and disadvantages.

## • JUnit
JUnit is a unit testing framework for the Java programming language. JUnit has been important in the development of test-driven development, and is one of a family of unit testing frameworks which is collectively known as xUnit that originated with SUnit.Some advantages and disadvantages are:
#### Advantages:
1. Due to its simplicity JUnit should be first option when testing the java applications. JUnit can be used separately or integrated with build tools like Maven and Ant and third party extensions.
2. In a web application JUnit test cases can be implemented in the DAO classes. This type of classes can be tested without a server.
3. JUnit can be employed to test a hierarchy of program code singularly or as multiple units.
#### Disadvantage:
1. JUnit has disadvantages in different testing areas, a major one being that it can only run tests on one JVM (Java virtual machine). As such developers are unable to test applications that require multiple JVMs such as opening a TCP Socket connection.

## • HTMLUnit
HtmlUnit is a headless web browser written in Java.

#### Advnatages:
1. It high-level manipulation of websites from other Java code, including filling and submitting forms and clicking hyperlinks.
2. It also provides access to the structure and the details within received web pages.
#### Disadvantages:
1. Elements layout and rendering can not be tested.
2. The JavaScript support is still not complete. And this is usually the main area of enhancements.

## • EmbUnit
Embedded Unit is unit testing framework for Embedded C System. Its design was copied from JUnit and CUnit and more, and then adapted somewhat for Embedded C System.
#### Advantages:
1. Embedded Unit does not require std C libs.
2. All objects are allocated to const area.
#### Disadvantages:
1. Not scalable 
2. Limited functionality

***
***