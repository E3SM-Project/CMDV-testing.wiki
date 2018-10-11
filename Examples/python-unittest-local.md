# Running local Python unittests

This will run unittests from lib/python. Test modules are in the tests subdirectory next to the modules to be tested.

For example the tests for lib/python/Config.py are located in lib/python/tests.

Running all unittests:

```bash
cmdv-test-runner --project lib/python
cmdv-test-runner --config Tests/config.test.yaml
```

