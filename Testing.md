
- [What are Tests](Testing#what-are-tests)
- [*Why* Test](Testing#why-test)
- [Levels of Testing](Testing#levels-of-testing)
- [*What* Should I Test and *How Much*?](Testing#what-should-i-test-and-how-much)
    - [Testing Plans (*When* Do I Test?)](Testing#testing-plans-when-do-i-test)
- [Testing Frameworks](Testing#testing-frameworks)
    - [PHPUnit](Testing#phpunit)
    - [Python Unittest](Testing#python-unittest)
    - [Pytest](Testing#pytest)

## What are Tests?
"Tests" are bits of code whose entire job is to verify that your other bits of code are behaving as they should. When you write code to accomplish a certain task, tests import that code, run it, and verify that the results are correct compared to what known-correct results should be.

## *Why* Test?


## Levels of Testing

- [ ] Unit Tests
- [ ] Functional Tests
- [ ] Integration Tests

## *What* Should I Test and *How Much*?

- [ ] How is Code Coverage measured?
- [ ] How much code should have high level, end-to-end tests?

Ideally every function would be would have unit tests. I get that one. But how much functional testing should we have? How about full on, integration tests?

These are interesting questions because the larger your tests are, the more assurance you have that your code is working the way that you are intending for it to, but the longer the tests have to run. If we have tests that end-to-end test every little feature on the entire platform, that suite of tests could take hours to days to run. So what does it look like to have practical "100%" coverage?

#### Testing Plans (*When* Do I Test?)

- [ ] When are which tests run?

Some of this section will probably be answered along with the sections about [[Jenkins|Developer Tools]] and [[Continuous Integration|Processes]], but what does it look like to automatically run tests in the quickest, most-productive, and most efficient way possible? Is there concurrency involved as well?

## Testing Frameworks

### PHPUnit
https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html

### Python Unittest
https://docs.python.org/2/library/unittest.html

### Pytest
http://pytest.org/latest/#

Pytest was created on the principle that you shouldn't need a ton of boiler-plate code to get your tests up and running (*cough* unittest). To get started writing tests with Pytest, you simply need to write a function that can be found via the [standard unittest naming conventions](https://pytest.org/latest/goodpractises.html#test-discovery) *(though [this can be changed](https://pytest.org/latest/example/pythoncollection.html))*. Then within this function, you simply need to make an `assert` statement for asserting test expectations. And that's it!

Example:
```
# content of test_sample.py
def func(x):
    return x + 1

def test_answer():
    assert func(3) == 5
```

#### Parametrizing Test Input
[Documentation link](https://pytest.org/latest/parametrize.html#parametrized-test-functions)
Pytest's parametrization allows you to send multiple inputs to the same test function, asserting independently on it each time. It is implemented using the `pytest.mark.parametrize` decorator and is ***super*** convenient and simple to use. Here's a pretty typical example:

```
# content of test_expectation.py
import pytest
@pytest.mark.parametrize("input,expected", [
    ("3+5", 8),
    ("2+4", 6),
    ("6*9", 42),
])
def test_eval(input, expected):
    assert eval(input) == expected
```

#### Fixtures
[Documentation link](https://pytest.org/latest/fixture.html#fixture)
The purpose of test fixtures is to provide a fixed baseline upon which tests can reliably and repeatedly execute. The pytest implementation of fixtures have some neat benefits over unittest's traditional setup, including:
- Fixtures have explicit names and are activated by declaring their use from test functions, modules, classes or whole projects, allowing you to choose the level that you need the given fixture.
- Fixtures are implemented in a modular manner, as each fixture name triggers a fixture function which can itself use other fixtures.

Test functions can receive fixture objects by naming them as an input argument. For each argument name, a fixture function with that name provides the fixture object. Fixture functions are registered by marking them with `@pytest.fixture`. Here's a simple, self-contained test module containing a fixture and a test function using it:

```
# content of ./test_smtpsimple.py
import pytest

@pytest.fixture
def smtp():
    import smtplib
    return smtplib.SMTP("smtp.gmail.com")

def test_ehlo(smtp):
    response, msg = smtp.ehlo()
    assert response == 250
```

Here, the test_ehlo needs the smtp fixture value. pytest will discover and call the `@pytest.fixture` marked smtp fixture function.

Here is the exact protocol used by pytest to call the test function this way:

1. pytest finds the `test_ehlo` because of the `test_` prefix. The test function needs a function argument named `smtp`. A matching fixture function is discovered by looking for a fixture-marked function named `smtp`.
2. `smtp()` is called to create an instance.
3. `test_ehlo(<SMTP instance>)` is called

Fixtures can also be defined with a `scope=` parameter. Extending the previous example, we can add a `scope='module'` parameter to the `@pytest.fixture` invocation to cause the decorated smtp fixture function to only be invoked once per test module.

Scope controls how often a fixture gets called. The default is "function".
Here are the options for scope:

| scope | frequency |
| :--- | :--- |
|function | Run once per test|
|class | Run once per class of tests|
|module | Run once per module|
|session | Run once per session|

#### Fixtures Support for unittest.TestCase
[Documentation link](https://pytest.org/latest/unittest.html#unittest-testcase)
By running your tests with `pytest`, you can use the pytest fixtures with your unittest-style tests as well. To do this, you take advantage of fixture's ability to [introspect the request context](https://pytest.org/latest/fixture.html#fixtures-can-introspect-the-requesting-test-context) and explicitly tell the class that you want to utilize a fixture like so:

```
# content of conftest.py

# we define a fixture function below and it will be "used" by
# referencing its name from tests

import pytest

@pytest.fixture(scope="class")
def db_class(request):
    class DummyDB:
        pass
    # set a class attribute on the invoking test context
    request.cls.db = DummyDB()       # <----- using request context
```
```
# content of test_unittest_db.py

import unittest
import pytest

@pytest.mark.usefixtures("db_class") # <----- explicit call
class MyTest(unittest.TestCase):
    def test_method1(self):
        assert hasattr(self, "db")
        assert 0, self.db   # fail for demo purposes

    def test_method2(self):
        assert 0, self.db   # fail for demo purposes
```

#### conftest
[Documentation link](https://pytest.org/latest/writing_plugins.html#conftest)
Having a `conftest.py` file within your test directory allows for you to run directory-specific plugins to pytest. This is a good place to include common, custom functions, decorators, fixtures, etc that you want to use throughout your test suite. `conftest.py` also lets you use the [pytest hooks](https://pytest.org/latest/writing_plugins.html#pytest-hook-reference).

Example fixture:
```
@pytest.fixture(scope='module')
def is_vagrant(request):
    """
    Fixture to allow tests or pieces of tests to be skipped.
    This is being set as a module variable to allow for the unittest-style tests to also utilize it.
    """
    request.module.is_vagrant = os.path.isdir('/vagrant')
    return request.module.is_vagrant
```

Example hooks usage:
```
def pytest_addoption(parser):
    """
    set up commandline option for specifying that even tests marked with @slow should run
    """
    parser.addoption('--runslow', action='store_true', help='run slow tests')


def pytest_runtest_setup(item):
    if 'slow' in item.keywords and not item.config.getoption('--runslow'):
        pytest.skip('need --runslow option to run')
```
