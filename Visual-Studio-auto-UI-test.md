## Use VS Automation To Test the User Interface
### Setup Visual Studio
1. In order to create coded UI tests, we needed to have an installed VS 2017 enterprise edition with "coded UI test" checkbox checked.
2. We added a new project to the solution named "CodedUITest". (There is a VS support for that which generates the base of the test)
### Create a new test
1. For creating a new test, a running instance of Journaley is needed (just running the exe file).
2. The CidedUITest1.cs file contains the tests. There is one function for each test annotated with the "TestMethod" annotation. To create a new test, we put the cursor into a function with the annotation "TestMethod" and press test -> Generate Code for UI test -> Use Coded UI Test Builder.
3. A window appears which helps us recording the UI events. For recording an event we had to press the "start recording" button (red target). After that made a chain of UI events and stopped recording.
4. To add an assertion for the test there is a button (black target button). In the popup window we could specify a new assertion with the "add assertion button".

### Discussion
* The generated tests won't build on appVeyor, because it requires a running instance of Journaley and the VC Coded UI Tester.
* The coded UI tester needs Visual Studio 2017 Enterprise edition, which I find a significant drawback.
* The UI tests seem slower then the Unit tests.

### References
Issue:
https://github.com/NewBoy22/Journaley/issues/9<br/>
VS coded UI test howto:
https://msdn.microsoft.com/en-us/library/dd286726.aspx 