## Prerequistits:
- git
- Python


## Steps
```bash
git clone --recursive git@github.com:E3SM-Project/CMDV-testing.git
cd CMDV-testing
source init.sh
git clone git@github.com:{ORGANIZATION}/{REPOSITORY}
cmdv-test-runner --config {REPOSITORY}/cmdv-testing.config.yaml
```

Step by step:

1. Install from github
    
    ```bash
    git clone --recursive git@github.com:E3SM-Project/CMDV-testing.git
    ```

2. Setup environment
    ```bash
    cd CMDV-testing
    source init.sh
    ```     
    This will add paths to ```PYTHONPATH``` and ```PATH``` for executables and libraries.

3. Execute the runner

    ```bash
    cmdv-test-runner --config cmdv-testing.config.yaml
    ```

    this will find all files with a given suffix defined in ```cmdv-testing.config.yaml``` and execute the workflows. The ```--test``` option can be used to run specific test workflows:

     ```bash
    cmdv-test-runner --test Tests/config.test.yaml
    ```