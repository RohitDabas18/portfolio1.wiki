# Pytest Framework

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
example: 
```
""" File name: test_example.py """
import pytest
def sum(n1, n2):
    return n1 + n2
def test_sum():
    assert sum(1,2) == 3
```

## Running Tests
```
pytest test_example.py
``` 


## 