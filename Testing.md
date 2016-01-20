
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

#### PHPUnit
https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html

#### Python Unittest
https://docs.python.org/2/library/unittest.html

#### Pytest
http://pytest.org/latest/#

Pytest works
