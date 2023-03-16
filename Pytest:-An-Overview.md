# Pytest Framework

## Team name: Team 12

## Introduction
Pytest is one of the most popular and easy to use test framework in Python. It provides a convenient way to automate the process of test execution by writing simple and scalable test cases for databases, APIs and User Interfaces.

## Advantages:
- Simple and easy syntax.
- Detects tests automatically.
- Can execute tests in parallel.
- Can select tests to be skipped.
- Can define subsets of tests to be executed.

## How to install
```
pip install pytest
```
## Conventions to create tests
- All files with tests should start or end with "test"
- While defining tests within class, classname should start with "Test"
- All test methods should start with "test_"

Example: 
```
""" Code file """
def sum(n1, n2):
    return n1 + n2

""" Test File name: test_example.py """
import pytest
def test_sum():
    assert sum(1,2) == 3
```

## Running Tests
```
pytest test_example.py
```
## Output
### Passing tests:

<img width="1070" alt="run" src="https://user-images.githubusercontent.com/90582474/225441967-5c997554-b79f-49e8-85be-aca84ae51934.png">

### Failing Tests:

<img width="1089" alt="Screenshot 2023-03-15 at 7 42 35 PM" src="https://user-images.githubusercontent.com/90582474/225488014-4234050a-1309-4b13-80d3-1d4d5bae7f74.png">


## Advanced Features
### Pytest Fixtures:
Pytest provides the powerful feature of creating fixtures which are the functions that get executed before every test function they are applied to. Fixtures help in setting up environment for each test, providing a baseline upon which the test can be executed repeatedly and reliably. They could be used to feed input data like database connections, test urls etc to multiple test functions that require them. The most important use of fixtures includes execution of setup and teardown phases for the tests.
A fixture can be defined by using ```@pytest.fixture``` notation above the functions's definition.
Example:
```
@pytest.fixture
def db_conn():
    // code to connect to db
```
To attach this fixture to a test function, ```db_conn``` can be passed as argument. Pytest makes sure to execute fixture prior to executing the test.

To make a fixture available to all test cases, we can make use of "Auto use" fixture by declaring ```@pytest.fixture(autouse=True)```

Fixtures promote reusability, modularity and even defining hierarchy between the fixtures to efficiently deal with dependencies without coding explicitly to handle them. 

Further scopes for each fixture can be defined to specify when should teardown for that fixture take place.

### Parametrized test functions
Apart from using fixtures to pass input data, the test functions can be parametrized using ```@pytest.mark.parametrize ``` decorator and passing argument names and values.
Example:
```
@pytest.mark.parametrize("a, b, expected", (2, 3, 5))
def test_sum(a, b, expected):
    assert sum(a, b) == expected
```

### Marking test cases:
Pytest provides functionality for both builtin as well as custom markers.

Some builtin markers in Pytest include ```skip, skipif, xfail, parametrize ``` 
Also, we can attached custom markers to the test functions especially while creating subsets out of a large collection of test cases i.e. to selectively execute only marked test cases.

## Configuration:
Pytest uses one of the following files to read the configuration depending on tools being used:
- pytest.ini: used in absence of any other tooling
- tox.ini: while using tox to test code in multiple environment
- setup.cfg: used when project has been packaged

Pytest provides a variety of configuration parameters. These could be further explored [here.](https://subscription.packtpub.com/book/web-development/9781789347562/2/ch02lvl1sec11/configuration-pytest-ini)

## Plugins
Pytest is highly extensible by providing huge number of plugins. There are around 1007 plugins available which can significantly improve overall experience of testing with Pytest. 

Pytest provides an easy way to integrate different plugins as once a plugin is installed, Pytest automatically finds and integrates it, without the need to explicitly activate the plugin.
Some of the popular plugins are:

- [pytest-sugar](https://pypi.org/project/pytest-sugar/): for getting more intuitive test results.
- [pytest-html](https://pypi.org/project/pytest-html/): for displaying results using webpage.
- [pytest-parallel](https://pypi.org/project/pytest-parallel/): for running tests in parallel.

## References:
[1] https://docs.pytest.org/en/7.2.x/#

[2] https://docs.pytest.org/en/7.2.x/reference/fixtures.html#fixture 

[3] https://www.guru99.com/pytest-tutorial.html

[4] https://docs.pytest.org/en/7.1.x/how-to/plugins.html

