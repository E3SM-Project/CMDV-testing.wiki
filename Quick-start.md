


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

3. Check out your project 
    ```bash 
    git clone git@github.com:${ORGANIZATION}/${REPOSITORY}
    ```
    or example project

    ```bash
    git clone git@github.com:E3SM-Project/CMDV-testing-examples
    cmdv-test-runner --config CMDV-testing-examples/cmdv-testing.config.yaml
    ```

4. Execute the runner
    ```bash
    cmdv-test-runner --config CMDV-testing-examples/cmdv-testing.config.yaml
    ```
