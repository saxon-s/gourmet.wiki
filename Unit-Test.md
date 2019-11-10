# Unit Test Framework

## Directory Structure
```
[gourmet root directory]
├───bin
├───build
├───data
├───gourmet
├───test
└───ui
```

## Command Line

### Test discovery

### Test execution


## Unit Test Template
```
import unittest


class TestCase(unittest.TestCase):
    def setUp(self):
        # prepare test fixture, e.g. create a temp file

    def tearDown(self):
        # remove test fixture, e.g. delete temp file

    def test_something(self):
        self.assertEqual(True, False)


if __name__ == '__main__':
    unittest.main()

```
## References
* [Introduction to Unit Test in Python](http://pythontesting.net/framework/unittest/unittest-introduction/)
* [Python unittest framework documentation](https://docs.python.org/2/library/unittest.html)
* [Introductory Tutorial on Python Unit Testing (including a detailed list of all of the assert statements available)](https://cgoldberg.github.io/python-unittest-tutorial/)
* [Python Unittest Framework Quick Guide](https://www.tutorialspoint.com/unittest_framework/unittest_framework_quick_guide.htm)
* [Python Unit Testing – Structuring Your Project](https://www.patricksoftwareblog.com/python-unit-testing-structuring-your-project/)
