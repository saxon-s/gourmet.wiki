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
## Assertions
| Method | Checks that |
|--------|-------------|
| assertEqual(a, b) | a == b |
| assertNotEqual(a, b) | a != b |
| assertTrue(x) | bool(x) is True |
| assertFalse(x) | bool(x) is False |
| assertIs(a, b) | a is b |
| assertIsNot(a, b) | a is not b |
| assertIsNone(x) | x is None |
| assertIsNotNone(x) | x is not None |
| assertIn(a, b) | a in b |
| assertNotIn(a, b) | a not in b |
| assertIsInstance(a, b) | isinstance(a, b) |
| assertNotIsInstance(a, b) | not isinstnace(a, b) |
| assertRaises(exc, fun, args, *kwds) | fun(*args, **kwds) raises exc |
| assertRaisesRegexp(exc, r, fun, args, *kwds) | round(a-b, 7) == 0 |
| assertAlmostEqual(a, b) | round(a-b, 7) == 0 |
| assertNotAlmostEqual(a, b) | round(a-b, 7) != 0 |
| assertGreater(a, b) | a > b |
| assertGreaterEqual(a, b) | a >= b |
| assertLess(a, b) | a < b |
| assertLessEqual(a, b) | a <= b |
| assertRegexpMatches(s, r) | r.search(s) |
| assertNotRegexpMatches(a, b) | not r.search(s) |
| assertItemsEqual(a, b) | sorted(a) == sorted(b) |
| assertDictContainsSubset(a, b) | All the key/value pairs in a exist in b |


## References
* [Introduction to Unit Test in Python](http://pythontesting.net/framework/unittest/unittest-introduction/)
* [Python unittest framework documentation](https://docs.python.org/2/library/unittest.html)
* [Introductory Tutorial on Python Unit Testing (including a detailed list of all of the assert statements available)](https://cgoldberg.github.io/python-unittest-tutorial/)
* [Python Unittest Framework Quick Guide](https://www.tutorialspoint.com/unittest_framework/unittest_framework_quick_guide.htm)
* [Python Unit Testing – Structuring Your Project](https://www.patricksoftwareblog.com/python-unit-testing-structuring-your-project/)
