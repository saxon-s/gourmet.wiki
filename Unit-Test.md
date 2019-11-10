# Unit Test Framework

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
[Python unittest framework quick guide](https://www.tutorialspoint.com/unittest_framework/unittest_framework_quick_guide.htm)