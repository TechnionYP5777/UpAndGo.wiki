# Minimum Coverage
The minimum code Coverage set by the course's staff is 75%.<br>
We use [Travis](https://docs.travis-ci.com/user/code-climate/) to check our code coverage.

# Test integrity
After every commit we do, Travis checks if all the tests maintained their integrity and didn't brake.<br>
Meaning, a few minutes after making a commit a green check mark should appear near the commit (if none of test broke),
please check for it after each code you commit to the system.    

# Test types
All the test are implemented in /src/test/java/ folder, divided by specific moduls (model/parse/loader/logic etc..)
## Unit Tests
Test a single element of the system, usually a single class. 

## Integration Tests
Verify that a few units (classes) can work together and are wired up correctly.

## End-to-End Tests
Test the complete flow of interactions throughout the system.